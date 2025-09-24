# VideoCall Hub - P2P Video Conferencing

A modern peer-to-peer video conferencing web application supporting up to 10 users per room using WebRTC mesh architecture.

## 🚀 Features

- **Instant Room Creation**: Create video call rooms instantly without registration
- **Easy Sharing**: Share room links for seamless participant joining
- **Multi-participant Support**: Up to 10 participants per room
- **Audio/Video Controls**: Mute/unmute audio and turn camera on/off
- **Responsive Design**: Clean, modern UI that works on all devices
- **P2P Architecture**: Direct peer-to-peer connections for optimal performance

## 🛠 Tech Stack

### Frontend
- **React** (with Vite for fast development)
- **TailwindCSS** for styling
- **WebRTC** for peer-to-peer connections
- **React Router** for navigation

### Backend
- **Node.js** with Express
- **WebSocket** for real-time signaling
- **CORS** enabled for cross-origin requests

## 📋 Prerequisites

- Node.js (v14 or higher)
- npm or yarn package manager

## 🏃‍♂️ Quick Start

### 1. Clone the repository
```bash
git clone https://github.com/IRONalways17/Video-Conference-APP-2.git
cd video-conference-app
```

### 2. Install dependencies
```bash
# Install root dependencies
npm install

# Install all project dependencies
npm run install:all
```

### 3. Start development servers
```bash
# Start backend (Terminal 1)
npm run dev:backend

# Start frontend (Terminal 2)  
npm run dev:frontend
```

### 4. Access the application
- Frontend: http://localhost:5173
- Backend: http://localhost:3001

## ⚙️ Environment Configuration

### Frontend Environment Variables
Create a `.env` file in the `frontend` directory:
```env
VITE_WS_URL=ws://localhost:3001
```

For production deployment:
```env
VITE_WS_URL=wss://your-backend-domain.com
```

## 🏗 Architecture

The application uses a **P2P WebRTC mesh architecture**:

- Each user connects directly to every other user in the room
- Backend server only handles signaling (establishing connections)
- Media streams are exchanged directly between peers
- Google's public STUN server handles NAT traversal

## 📱 Usage

1. **Create Room**: Visit the homepage and click "Create New Room"
2. **Share Link**: Copy and share the room URL with participants
3. **Join Room**: Participants click "Join Room" and grant camera/microphone permissions
4. **Control Media**: Use the control panel to mute/unmute or toggle camera
5. **Leave Room**: Click the leave button to exit the call

## 📁 Project Structure

```
video-conference-app/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── HomePage.jsx      # Landing page
│   │   │   ├── RoomPage.jsx      # Video call room
│   │   │   ├── VideoGrid.jsx     # Video participants display
│   │   │   └── Controls.jsx      # Media controls
│   │   ├── App.jsx               # Main app component
│   │   ├── main.jsx              # Entry point
│   │   └── index.css             # Global styles
│   ├── public/                   # Static assets
│   └── package.json              # Frontend dependencies
└── backend/
    ├── server.js                 # WebSocket signaling server
    └── package.json              # Backend dependencies
```

## 🚀 Deployment

### Frontend
Can be deployed to platforms like:
- Vercel
- Netlify  
- GitHub Pages

### Backend
Can be deployed to platforms like:
- Render
- Railway
- Heroku

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Aaryan Choudhary**

- GitHub: [@IRONalways17](https://github.com/IRONalways17)

## 🙏 Acknowledgments

- WebRTC community for excellent documentation
- Google for providing free STUN servers
- The open-source community for inspiration and tools
