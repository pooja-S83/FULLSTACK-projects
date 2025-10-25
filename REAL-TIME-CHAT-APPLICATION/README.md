<h3>💬 Real-Time Chat Application</h3>
<br>
A Flask + Socket.IO powered real-time chat web app that lets multiple users join chat rooms, send and receive messages instantly — similar to WhatsApp’s basic group chat functionality.

<h5>🚀 Features</h5>
<br>
✅ Real-time messaging using Flask-SocketIO.
<br>
✅ Users can create or join chat rooms dynamically.
<br>
✅ Messages are broadcast to all users in a room instantly.
<br>
✅ Clean and responsive WhatsApp-like chat UI.
<br>
✅ Message alignment (left/right) based on sender.
<br>
✅ Auto-scroll and smooth chat animations.
<br>
✅ Lightweight — no database required (rooms are managed in-memory).

<br>
<h5>🛠️ Tech Stack</h5>

| Layer                       | Technology                         |
<br>
| --------------------------- | ---------------------------------- |
<br>
| Frontend                    | HTML, CSS, JavaScript              |
<br>
| **Backend**                 | Flask (Python)                     |
<br>
| **Real-Time Communication** | Flask-SocketIO                     |
<br>
| **Templating Engine**       | Jinja2                             |
<br>
| **Styling**                 | Custom CSS (WhatsApp-style layout) |
<br>

<h5>📂 Project Structure</h5>
<br>
REAL-TIME-CHAT-APPLICATION/
<br>
│
<br>
├── main.py                # Flask main app
<br>
├── templates/
<br>
│   ├── base.html
<br>
│   ├── home.html
<br>
│   └── room.html
<br>
│
<br>
├── static/
<br>
│   └── css/
<br>
│       └── style.css
<br>
│
<br>
└── README.md
<br>
<br>
<br>

<h5>💡 How It Works</h5>

1.A user visits the home page and enters a username and room code (or creates one).
<br>
2.The user joins the selected room via Socket.IO connection.
<br>
3.Messages are sent and received in real-time — instantly visible to all users in the same room.
<br>
4. Messages are aligned:
<br>
      Right: your messages
<br>
      Left: messages from others
<br>

