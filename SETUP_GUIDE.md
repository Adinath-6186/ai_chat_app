# 🚀 ChatApp — Complete Setup Guide

## Production-Ready Real-Time Chat System
**Stack:** Flutter + Node.js + Socket.io + MongoDB + FCM

---

## 📁 Complete Folder Structure

```
chatapp/
│
├── backend/                          # Node.js Express API
│   ├── src/
│   │   ├── server.js                 # Entry point
│   │   ├── app.js                    # Express config + middleware
│   │   ├── config/
│   │   │   ├── database.js           # MongoDB connection
│   │   │   └── cloudinary.js         # Media upload config
│   │   ├── controllers/
│   │   │   ├── authController.js     # Login/Register/Refresh
│   │   │   ├── chatController.js     # Chat CRUD
│   │   │   ├── messageController.js  # Message CRUD + real-time
│   │   │   ├── userController.js     # User search/profile
│   │   │   └── mediaController.js    # File upload
│   │   ├── middleware/
│   │   │   ├── authMiddleware.js     # JWT protect middleware
│   │   │   ├── errorMiddleware.js    # Global error handler
│   │   │   └── validateMiddleware.js # express-validator
│   │   ├── models/
│   │   │   ├── User.js               # User schema
│   │   │   ├── Chat.js               # Chat/Group schema
│   │   │   └── Message.js            # Message schema
│   │   ├── routes/
│   │   │   ├── authRoutes.js
│   │   │   ├── chatRoutes.js
│   │   │   ├── messageRoutes.js
│   │   │   ├── userRoutes.js
│   │   │   └── mediaRoutes.js
│   │   ├── services/
│   │   │   ├── authService.js        # JWT token management
│   │   │   └── notificationService.js # FCM push notifications
│   │   ├── socket/
│   │   │   └── socketManager.js      # Socket.io event hub
│   │   └── utils/
│   │       ├── logger.js             # Winston logger
│   │       ├── appError.js           # Custom error class
│   │       └── encryption.js        # AES-256 message encryption
│   ├── .env.example
│   └── package.json
│
└── flutter_app/                      # Flutter mobile app
    ├── lib/
    │   ├── main.dart                 # App entry + DI
    │   ├── core/
    │   │   ├── constants/
    │   │   │   └── app_constants.dart
    │   │   ├── network/
    │   │   │   ├── api_client.dart   # Dio + interceptors
    │   │   │   └── socket_service.dart # Socket.io streams
    │   │   ├── router/
    │   │   │   └── app_router.dart   # GoRouter navigation
    │   │   └── theme/
    │   │       └── app_theme.dart    # Light/Dark themes
    │   ├── data/
    │   │   ├── datasources/
    │   │   │   └── local/
    │   │   │       └── message_cache.dart # Hive caching
    │   │   ├── models/
    │   │   │   ├── user_model.dart
    │   │   │   └── message_model.dart # + ChatModel
    │   │   └── repositories/
    │   │       ├── auth_repository_impl.dart
    │   │       ├── chat_repository_impl.dart
    │   │       ├── message_repository_impl.dart
    │   │       └── media_repository.dart
    │   ├── domain/
    │   │   └── entities/
    │   │       ├── user_entity.dart
    │   │       └── message_entity.dart # + ChatEntity
    │   ├── presentation/
    │   │   ├── providers/
    │   │   │   ├── auth_provider.dart
    │   │   │   ├── chat_provider.dart
    │   │   │   ├── message_provider.dart
    │   │   │   └── connectivity_provider.dart
    │   │   ├── screens/
    │   │   │   ├── auth/
    │   │   │   │   └── auth_screens.dart  # Login + Register
    │   │   │   ├── home/
    │   │   │   │   └── chat_list_screen.dart
    │   │   │   └── chat/
    │   │   │       └── chat_screen.dart
    │   │   └── widgets/
    │   │       ├── chat/
    │   │       │   ├── message_bubble.dart
    │   │       │   ├── typing_indicator.dart
    │   │       │   ├── reply_preview.dart
    │   │       │   └── date_separator.dart
    │   │       └── common/
    │   │           ├── avatar_widget.dart
    │   │           └── message_status_icon.dart
    │   └── services/
    │       └── notification_service.dart
    └── pubspec.yaml
```

---

## 🛠️ Backend Setup (Step-by-Step)

### Prerequisites
- Node.js >= 18.x
- MongoDB (local or Atlas)
- Cloudinary account (free tier works)

### Step 1 — Install dependencies
```bash
cd chatapp/backend
npm install
npm install streamifier  # for Cloudinary stream uploads
```

### Step 2 — Configure environment
```bash
cp .env.example .env
# Edit .env with your values:
# - MONGODB_URI
# - JWT_SECRET (32+ chars, random string)
# - JWT_REFRESH_SECRET (different 32+ chars)
# - CLOUDINARY credentials
# - FCM_SERVER_KEY (from Firebase Console)
# - MESSAGE_ENCRYPTION_KEY (exactly 32 chars)
```

### Step 3 — Create logs directory
```bash
mkdir -p backend/logs
```

### Step 4 — Run the server
```bash
# Development (auto-restart on changes)
npm run dev

# Production
npm start
```

### Step 5 — Verify it's running
```bash
curl http://localhost:3000/health
# Should return: {"success":true,"message":"ChatApp API is running",...}
```

---

## 📱 Flutter Setup (Step-by-Step)

### Prerequisites
- Flutter >= 3.0 (run `flutter doctor`)
- Xcode (for iOS) / Android Studio (for Android)

### Step 1 — Install dependencies
```bash
cd chatapp/flutter_app
flutter pub get
```

### Step 2 — Configure API URL
Edit `lib/core/constants/app_constants.dart`:
```dart
// For physical device testing (replace with your local IP):
static const String apiBaseUrl = 'http://192.168.1.x:3000/api/v1';
static const String socketUrl = 'http://192.168.1.x:3000';

// For production:
static const String apiBaseUrl = 'https://api.yourdomain.com/api/v1';
static const String socketUrl = 'https://api.yourdomain.com';
```

### Step 3 — Android permissions
Add to `android/app/src/main/AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
<uses-permission android:name="android.permission.READ_MEDIA_IMAGES"/>
<uses-permission android:name="android.permission.READ_MEDIA_VIDEO"/>
<uses-permission android:name="android.permission.CAMERA"/>
<uses-permission android:name="android.permission.RECORD_AUDIO"/>
```

### Step 4 — iOS permissions
Add to `ios/Runner/Info.plist`:
```xml
<key>NSCameraUsageDescription</key>
<string>Camera access for sending photos</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>Photo library access for sending images</string>
<key>NSMicrophoneUsageDescription</key>
<string>Microphone access for voice messages</string>
```

### Step 5 — FCM Setup (Push Notifications)
1. Create project at https://console.firebase.google.com
2. Add Android app → download `google-services.json` → place in `android/app/`
3. Add iOS app → download `GoogleService-Info.plist` → add to `ios/Runner/`
4. Add to `android/build.gradle`:
   ```groovy
   classpath 'com.google.gms:google-services:4.4.0'
   ```
5. Add to `android/app/build.gradle`:
   ```groovy
   apply plugin: 'com.google.gms.google-services'
   ```

### Step 6 — Run the app
```bash
flutter run
```

---

## 🔌 Complete API Reference

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/auth/register` | Register new user |
| POST | `/api/v1/auth/login` | Login with email/password |
| POST | `/api/v1/auth/refresh` | Refresh access token |
| POST | `/api/v1/auth/logout` | Logout (invalidate token) |
| GET | `/api/v1/auth/me` | Get current user |

### Chats
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/chats` | Get all user chats |
| GET | `/api/v1/chats/:chatId` | Get chat by ID |
| POST | `/api/v1/chats/private` | Create/get private chat |
| POST | `/api/v1/chats/group` | Create group chat |
| PATCH | `/api/v1/chats/:chatId/settings` | Pin/archive/mute chat |
| PATCH | `/api/v1/chats/:chatId/participants` | Add/remove group members |

### Messages
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/messages/:chatId` | Get messages (paginated) |
| POST | `/api/v1/messages` | Send message |
| PATCH | `/api/v1/messages/:chatId/seen` | Mark messages as seen |
| PATCH | `/api/v1/messages/:messageId/edit` | Edit message |
| DELETE | `/api/v1/messages/:messageId` | Delete message |
| POST | `/api/v1/messages/:messageId/forward` | Forward message |

### Media
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/media/upload` | Upload file (multipart) |
| DELETE | `/api/v1/media/:publicId` | Delete file |

### Users
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/users/search?q=` | Search users |
| GET | `/api/v1/users/:userId` | Get user profile |
| PATCH | `/api/v1/users/profile` | Update own profile |
| PATCH | `/api/v1/users/fcm-token` | Update FCM token |
| POST | `/api/v1/users/:userId/block` | Block user |
| DELETE | `/api/v1/users/:userId/block` | Unblock user |

---

## ⚡ Socket.io Events Reference

### Client → Server
```javascript
socket.emit('join_chat', chatId)          // Join a chat room
socket.emit('leave_chat', chatId)         // Leave a chat room
socket.emit('typing_start', { chatId })   // User started typing
socket.emit('typing_stop', { chatId })    // User stopped typing
socket.emit('message_delivered', { messageId, chatId }) // Ack delivery
socket.emit('ping_presence', [userId1, userId2], cb)    // Check online status
```

### Server → Client
```javascript
socket.on('new_message', { message, chatId })           // New incoming message
socket.on('message_sent', { message, clientMsgId })     // Your message confirmed
socket.on('message_edited', { messageId, content })     // Message was edited
socket.on('message_deleted', { messageId, deleteFor })  // Message was deleted
socket.on('message_status_update', { messageId, status }) // Delivered/seen update
socket.on('messages_seen', { chatId, seenBy })          // Blue tick update
socket.on('typing', { chatId, userId, user })           // Someone is typing
socket.on('stopped_typing', { chatId, userId })         // Typing stopped
socket.on('user_online', { userId })                    // User came online
socket.on('user_offline', { userId, lastSeen })         // User went offline
socket.on('chat_created', { chat })                     // New group created
socket.on('group_updated', { chat, action })            // Group members changed
```

---

## 🗄️ Database Schema

### Users Collection
```json
{
  "_id": "ObjectId",
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "+1234567890",
  "password": "hashed_bcrypt",
  "profilePic": "https://cloudinary.com/...",
  "about": "Hey there!",
  "isOnline": false,
  "lastSeen": "ISODate",
  "fcmTokens": ["token1", "token2"],
  "refreshTokens": ["jwt_refresh_1"],
  "blockedUsers": ["ObjectId"],
  "settings": {
    "notifications": true,
    "readReceipts": true,
    "lastSeenVisibility": "everyone"
  },
  "createdAt": "ISODate",
  "updatedAt": "ISODate"
}
```

### Chats Collection
```json
{
  "_id": "ObjectId",
  "type": "private|group|broadcast",
  "participants": ["ObjectId"],
  "name": "Group Name (groups only)",
  "groupIcon": "URL",
  "admins": ["ObjectId"],
  "createdBy": "ObjectId",
  "lastMessage": "ObjectId → Message",
  "userSettings": [
    {
      "user": "ObjectId",
      "isMuted": false,
      "isArchived": false,
      "isPinned": false,
      "unreadCount": 5
    }
  ],
  "updatedAt": "ISODate"
}
```

### Messages Collection
```json
{
  "_id": "ObjectId",
  "chatId": "ObjectId",
  "senderId": "ObjectId",
  "type": "text|image|video|audio|document|system",
  "content": "AES-256 encrypted string",
  "media": {
    "url": "https://...",
    "thumbnailUrl": "https://...",
    "mimeType": "image/jpeg",
    "fileName": "photo.jpg",
    "fileSize": 102400,
    "width": 1920,
    "height": 1080,
    "duration": 30.5
  },
  "statuses": [
    { "user": "ObjectId", "status": "seen", "timestamp": "ISODate" }
  ],
  "aggregateStatus": "sent|delivered|seen",
  "replyTo": "ObjectId → Message",
  "isForwarded": false,
  "isEdited": false,
  "editHistory": [{ "content": "old text", "editedAt": "ISODate" }],
  "isDeletedForEveryone": false,
  "deletedFor": ["ObjectId"],
  "clientMsgId": "uuid-v4",
  "reactions": [{ "user": "ObjectId", "emoji": "❤️" }],
  "createdAt": "ISODate"
}
```

---

## 🔒 Security Best Practices Implemented

1. **JWT Authentication** — Access + Refresh token rotation
2. **Password Hashing** — bcrypt with 12 salt rounds
3. **Message Encryption** — AES-256-CBC at rest
4. **Rate Limiting** — 100 requests per 15 minutes per IP
5. **Helmet.js** — HTTP security headers
6. **CORS** — Whitelist-based origin control
7. **Input Validation** — express-validator on all inputs
8. **File Upload** — MIME type whitelist, 50MB max
9. **Deduplication** — clientMsgId prevents duplicate messages
10. **Token Revocation** — Refresh tokens stored + can be invalidated

---

## ⚙️ Performance Optimizations

1. **Cursor-based Pagination** — Load 30 messages at a time using `before` timestamp
2. **Socket rooms** — Messages only sent to relevant participants
3. **Hive local cache** — Messages cached on device for instant loading
4. **Cloudinary CDN** — Auto-format/quality optimization for images
5. **Mongoose connection pooling** — `maxPoolSize: 10`
6. **Optimistic UI** — Messages shown instantly, confirmed server-side
7. **Lazy loading media** — `CachedNetworkImage` with placeholder
8. **Debounced typing** — 1 second debounce before emitting stop-typing

---

## 🌍 Production Deployment

### Backend (Docker)
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY src/ ./src/
EXPOSE 3000
CMD ["node", "src/server.js"]
```

### Recommended Services
- **Backend**: Railway, Render, AWS EC2, or DigitalOcean
- **MongoDB**: MongoDB Atlas (free M0 cluster to start)
- **Media**: Cloudinary (free tier = 25GB storage)
- **Push**: Firebase Cloud Messaging (free)
- **CDN**: Cloudflare (free tier)

### Environment Variables for Production
```env
NODE_ENV=production
PORT=3000
MONGODB_URI=mongodb+srv://...
JWT_SECRET=<64-char random string>
JWT_REFRESH_SECRET=<different 64-char string>
MESSAGE_ENCRYPTION_KEY=<exactly 32 chars>
CLOUDINARY_CLOUD_NAME=...
FCM_SERVER_KEY=...
ALLOWED_ORIGINS=https://yourapp.com
```

---

## 🧩 Extending the System

### Add Voice Messages
1. Install `record` Flutter package
2. Record audio → upload via `/media/upload`
3. Send as `type: 'audio'` with `media.duration`
4. Play with `just_audio` package

### Add End-to-End Encryption (E2E)
1. Generate RSA key pair per user on registration
2. Store public key on server
3. Encrypt with recipient's public key before sending
4. Decrypt with own private key on receive

### Add Message Search
1. Add MongoDB text index on `content` field
2. Create `GET /messages/search?q=&chatId=` endpoint
3. Add search bar to chat screen

### Scale to Multi-Instance
1. Replace in-memory `userSocketMap` with Redis adapter:
   ```bash
   npm install @socket.io/redis-adapter ioredis
   ```
2. Update `socketManager.js`:
   ```javascript
   const { createAdapter } = require('@socket.io/redis-adapter');
   const { createClient } = require('ioredis');
   const pubClient = createClient({ url: process.env.REDIS_URL });
   const subClient = pubClient.duplicate();
   io.adapter(createAdapter(pubClient, subClient));
   ```

---

## ✅ Feature Checklist

- [x] JWT auth with token refresh
- [x] One-to-one chat
- [x] Group chat (with admin controls)
- [x] Real-time messaging via Socket.io
- [x] Message delivery status (sent/delivered/seen)
- [x] Blue tick (read receipts)
- [x] Typing indicator with animation
- [x] Online/offline presence
- [x] Reply to message
- [x] Forward message
- [x] Edit message
- [x] Delete message (for me / for everyone)
- [x] Pin/archive/mute chat
- [x] Image/video/audio/document sharing
- [x] Push notifications (FCM)
- [x] Pagination (cursor-based)
- [x] Local message caching (Hive)
- [x] Message encryption (AES-256)
- [x] Duplicate message prevention (clientMsgId)
- [x] Offline queue / retry failed messages
- [x] Optimistic UI updates
- [x] Emoji support
- [x] Offline banner
- [x] Clean Architecture (Entity → Repository → Provider → UI)
