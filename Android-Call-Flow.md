# Incoming call handling: architecture, bugs, and fixes

This documents the native Android incoming-call flow (self-managed `ConnectionService` +
Cordova WebView) and a set of bugs found/fixed around answering calls, along with the
reasoning behind some non-obvious implementation choices.

## Flow overview

1. FCM push arrives → `CustomFCMReceiverPlugin` starts `MyConnectionService` with action
   `INCOMING_CALL_INVITE`.
2. `MyConnectionService.onStartCommand()` calls `TelecomManager.addNewIncomingCall()`, which
   triggers `onCreateIncomingConnection()` → creates an `IncomingCallConnection`, stored in
   `connectionMap` keyed by `sessionId`.
3. `onShowIncomingCallUi()` builds an `IncomingCallNotification` (call-style notification with
   Answer/Decline actions, plus a full-screen intent to `IncomingCallActivity` for the
   lockscreen case).
4. Answering can happen two ways:
   - Tapping "Answer" on the notification → launches `IncomingCallActivity` with
     `autoAnswer=true` → `onAnswerClicked()`.
   - Declining via the notification's plain broadcast action goes straight to
     `CallActionReceiver` without involving `IncomingCallActivity`.
5. `onAnswerClicked()` broadcasts `"answerCall"` to `CallActionReceiver` →
   `IncomingCallConnection.onAnswer()` → `MyConnectionService.showWebApp()` brings
   `MainActivity` forward with intent extras (`userAction`, `payload`, `fromLockscreen`) and
   calls `CordovaCall.emitDurableEvent("answer", ...)`.
6. The web app receives the answer event/intent and is expected to call `connectCall()`
   (`CordovaCall` plugin action), which moves the `Connection` to `STATE_ACTIVE`.
7. `IncomingCallConnection` has a 15s grace period (`ANSWER_CONNECT_TIMEOUT_MS`) after
   `onAnswer()`: if the web app never calls `connectCall()`, `abortIfStillNotConnected()`
   force-disconnects the stuck call.

### Sequence diagram: push → ringing → answered → connected

```mermaid
sequenceDiagram
    participant FCM as FCM push
    participant Plugin as CustomFCMReceiverPlugin
    participant Svc as MyConnectionService
    participant Telecom as Android Telecom
    participant Conn as IncomingCallConnection
    participant Notif as IncomingCallNotification
    participant JS as Web app (JS)

    FCM->>Plugin: incoming_phone_call payload
    Plugin->>Svc: startService(INCOMING_CALL_INVITE)
    Svc->>Telecom: addNewIncomingCall()
    Telecom->>Svc: onCreateIncomingConnection()
    Svc->>Conn: new IncomingCallConnection()
    Svc->>Svc: connectionMap.put(sessionId, conn)
    Conn->>Notif: onShowIncomingCallUi() → build + show notification
    Note over Conn: state = RINGING

    Note over Notif: user answers (see decision flow below)
    Conn->>Svc: startCallAudioService() + showWebApp()
    Svc->>JS: bring MainActivity forward (intent extras)
    Svc->>JS: emitDurableEvent("answer", payload)
    Conn->>Conn: start 15s grace-period timer

    alt web app calls connectCall() in time
        JS->>Conn: connectCall() → setActive()
        Note over Conn: state = ACTIVE
        Conn->>Conn: cancel grace-period timer
    else grace period expires first
        Conn->>Conn: abortIfStillNotConnected() → onAbort()
        Note over Conn: state = DISCONNECTED (stuck call torn down)
    end
```

### Flowchart: answer/decline decision paths

```mermaid
flowchart TD
    A[Notification shown] -->|tap Answer| B["IncomingCallActivity (autoAnswer=true)"]
    A -->|full-screen intent, e.g. locked device| B
    A -->|tap Decline action| C[CallActionReceiver: declineCall]

    B --> D[onAnswerClicked]
    D --> E["broadcast answerCall → CallActionReceiver"]
    D --> F["CordovaCall.showMainActivityOnLockscreen()\n(window flags only)"]
    D --> G["finishSelf()\n(finish() unless this activity is the task root)"]

    E --> H[IncomingCallConnection.onAnswer]
    H --> I[startCallAudioService]
    H --> J["MyConnectionService.showWebApp()\n(single startActivity + intent extras)"]
    H --> K["CordovaCall.emitDurableEvent('answer')"]

    C --> L[IncomingCallConnection.onReject]
    L --> M[setDisconnected + destroy]
    L --> J
```
