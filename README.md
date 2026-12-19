# Meet Vaghela

**Flutter developer · Dart & Kotlin**

I build mobile apps for live communication and offline work. I use Flutter for the interface and Kotlin when I need Android features like picture-in-picture during a video call.

## Selected projects

### WebRTC · One-to-one video and audio calls

![WebRTC incoming call, live video with PiP, and in-call chat screens](assets/webrtc.jpg)

[Watch the demo](https://drive.google.com/file/d/1uEESGsn_JKzqPaayT0LdlqGPnM4jiTsp/view?usp=sharing) · [View source and call flow](https://github.com/MeetVaghela1911/webrtc_project)

I built this demo to explore how two phones establish a call and keep their controls in sync. Firestore handles signaling, while a WebRTC data channel carries chat messages and mute updates directly between devices. BLoC tracks call state, and Kotlin handles Android picture-in-picture and ringtones.

### Nexora · AI chat

![Nexora sign-in and chat screens](assets/nexora.webp)

Nexora streams replies from multiple NVIDIA NIM models as they arrive. I used Dio to handle server-sent events and Hive to keep previous conversations searchable offline. Firebase handles sign-in and syncs chat history across devices.

### Stitch · Tailoring shop management

![Stitch dashboard with deliveries, orders and payments](assets/stitch.webp)

Stitch helps tailors reuse a returning customer’s measurements, schedule deliveries and track outstanding payments. I used Isar to keep orders available offline and added cloud sync and support for 11 languages.

---

[Browse my repositories](https://github.com/MeetVaghela1911?tab=repositories)
