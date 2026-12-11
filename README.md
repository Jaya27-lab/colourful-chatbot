
<!DOCTYPE html>
<html>
<head>
<title>Barbie Chatbot</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #ff9acb, #d9a7ff, #ffc0e8);
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 15px;
}

.chat-container {
    width: 100%;
    max-width: 400px;
    background: white;
    border-radius: 25px;
    padding: 20px;
    box-shadow: 0 10px 30px #b84c91;
}

h1 {
    text-align: center;
    color: #ff1493;
    font-size: 30px;
}

.subtitle {
    text-align: center;
    color: #a64ca6;
}

.chat-box {
    height: 300px;
    overflow-y: auto;
    background: #fff0f8;
    border-radius: 18px;
    padding: 15px;
    margin: 15px 0;
}

.message {
    padding: 12px;
    border-radius: 15px;
    margin: 10px 0;
    max-width: 85%;
    word-wrap: break-word;
}

.bot {
    background: #ffd1e8;
    color: #9c1761;
}

.user {
    background: #d9b3ff;
    color: #542080;
    margin-left: auto;
}

.input-area {
    display: flex;
    gap: 8px;
}

input {
    flex: 1;
    min-width: 0;
    padding: 12px;
    border: 2px solid #ff69b4;
    border-radius: 20px;
    outline: none;
}

button {
    background: linear-gradient(45deg, #ff1493, #b266ff);
    color: white;
    border: none;
    padding: 12px 17px;
    border-radius: 20px;
    font-weight: bold;
    cursor: pointer;
}

button:hover {
    opacity: 0.8;
}

.footer {
    text-align: center;
    color: #e754a5;
    margin-top: 15px;
    font-size: 13px;
}
</style>
</head>

<body>

<div class="chat-container">

<h1>🎀 Barbie Chatbot 🎀</h1>
<p class="subtitle">💗 Your Cute AI Friend 💗</p>

<div class="chat-box" id="chatBox">
<div class="message bot">
Hello! 💕 Welcome to Barbie Chatbot!<br>
How can I help you? 🌸
</div>
</div>

<div class="input-area">
<input type="text" id="userInput"
placeholder="Type your message...">

<button onclick="sendMessage()">Send 💖</button>
</div>

<p class="footer">✨ Made with Love 💗 ✨</p>

</div>

<script>

function sendMessage() {

let input = document.getElementById("userInput");
let chatBox = document.getElementById("chatBox");

let message = input.value.trim();

if (message === "") return;

chatBox.innerHTML +=
'<div class="message user">' + message + '</div>';

let reply = "Wow! 💖 Nice to chat with you!";

if (message.toLowerCase().includes("hi") ||
    message.toLowerCase().includes("hello")) {
    reply = "Hi! 💕 Welcome! How are you?";
}
else if (message.toLowerCase().includes("name")) {
    reply = "I am Barbie Chatbot! 🎀";
}
else if (message.toLowerCase().includes("how are you")) {
    reply = "I am fine! Thank you! 💗";
}
else if (message.toLowerCase().includes("bye")) {
    reply = "Bye! Have a lovely day! 🌸";
}

chatBox.innerHTML +=
'<div class="message bot">' + reply + '</div>';

input.value = "";
chatBox.scrollTop = chatBox.scrollHeight;

}

document.getElementById("userInput")
.addEventListener("keypress", function(event) {
    if (event.key === "Enter") {
        sendMessage();
    }
});

</script>

</body>
</html>

