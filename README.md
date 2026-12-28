# My-AI-chatbot

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Chatbot</title>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #eef2f8;
}

.container {
  max-width: 450px;
  margin: 40px auto;
  background: white;
  border-radius: 15px;
  overflow: hidden;
  box-shadow: 0 4px 15px #0002;
}

.header {
  background: #1769aa;
  color: white;
  padding: 20px;
  text-align: center;
}

#chat {
  height: 400px;
  overflow-y: auto;
  padding: 15px;
}

.message {
  padding: 12px;
  margin: 10px 0;
  border-radius: 12px;
  max-width: 80%;
}

.user {
  background: #dcecff;
  margin-left: auto;
}

.bot {
  background: #eeeeee;
}

.input-area {
  display: flex;
  padding: 12px;
  gap: 8px;
}

input {
  flex: 1;
  padding: 13px;
  border: 1px solid #ccc;
  border-radius: 20px;
  min-width: 0;
}

button {
  background: #1769aa;
  color: white;
  border: none;
  padding: 12px 18px;
  border-radius: 20px;
}
</style>
</head>

<body>

<div class="container">
  <div class="header">
    <h2>My AI Chatbot</h2>
    <p>Ask me anything!</p>
  </div>

  <div id="chat">
    <div class="message bot">
      Hello! Welcome. How can I help you?
    </div>
  </div>

  <div class="input-area">
    <input id="message" placeholder="Type a message..."
    onkeydown="if(event.key==='Enter') sendMessage()">
    <button onclick="sendMessage()">Send</button>
  </div>
</div>

<script>
function sendMessage() {
  let input = document.getElementById("message");
  let chat = document.getElementById("chat");
  let text = input.value.trim();

  if (text === "") return;

  chat.innerHTML +=
    `<div class="message user"></div>`;

  chat.lastElementChild.textContent = text;

  let answer = "I'm still learning. Please ask me another question.";

  let question = text.toLowerCase();

  if (question.includes("hello") ||
      question.includes("hi")) {
    answer = "Hello! How are you doing today?";
  }
  else if (question.includes("name")) {
    answer = "I am My AI Chatbot!";
  }
  else if (question.includes("how are you")) {
    answer = "I'm doing great! Thanks for asking.";
  }
  else if (question.includes("help")) {
    answer = "Sure! What do you need help with?";
  }
  else if (question.includes("bye")) {
    answer = "Goodbye! Have a wonderful day.";
  }

  chat.innerHTML +=
    `<div class="message bot"></div>`;

  chat.lastElementChild.textContent = answer;

  input.value = "";
  chat.scrollTop = chat.scrollHeight;
}
</script>

</body>
</html>
