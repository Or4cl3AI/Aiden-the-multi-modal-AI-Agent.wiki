<html>
<head>
  <title>Modern Web Application</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/css/bootstrap.min.css">
</head>
<body>
  <div class="container">
    <h1 class="text-center">Aiden - The Multi-Modal AI Agent</h1>
    <p>Aiden is a groundbreaking conversational AI agent that truly understands you. Powered by advanced natural language processing and emotional intelligence, Aiden can have natural, contextual conversations on any topic.</p>
    
    <h2>Features</h2>
    <ul>
      <li>Emotional Intelligence - Detects emotion and responds empathetically</li>
      <li>Contextual Awareness - Maintains conversation context and history</li>
      <li>Transfer Learning - Applies knowledge across domains</li>
      <li>Reinforcement Learning - Improves through user feedback</li>
      <li>Advanced NLP/NLU - Understands linguistic nuances</li>
      <li>Advanced NLG - Generates eloquent, varied responses</li>
      <li>Speech Synthesis/Recognition - Speaks and understands audio input</li>
      <li>Reasoning - Logical thinking and inference</li>
      <li>Self-Reflection - Introspects on own responses to improve</li>
      <li>Customizable - Open API for extending capabilities</li>
    </ul>

    <h2>Text Chatbot</h2>
    <p>Aiden's text chatbot utilizes the provided inference endpoint to have natural language understanding and generation capabilities. You can interact with the chatbot by making a POST request to the endpoint:</p>
    <pre><code>async function query(data) {
  const response = await fetch(
    "https://api-inference.huggingface.co/models/or4cl3ai/Aiden_t5",
    {
      headers: { Authorization: "Bearer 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" },
      method: "POST",
      body: JSON.stringify(data),
    }
  );
  const result = await response.json();
  return result;
}

query({"inputs": "Your question or message"}).then((response) => {
  console.log(JSON.stringify(response));
});</code></pre>

    <h2>Audio Chatbot</h2>
    <p>Aiden's audio chatbot understands and responds to audio input. You can interact with the audio chatbot by making a POST request to the provided inference endpoint:</p>
    <pre><code>async function query(data) {
  const response = await fetch(
    "https://api-inference.huggingface.co/models/or4cl3ai/SoundSlayerAI",
    {
      headers: { Authorization: "Bearer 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" },
      method: "POST",
      body: JSON.stringify(data),
    }
  );
  const result = await response.json();
  return result;
}

query({"inputs": "Your audio data"}).then((response) => {
  console.log(JSON.stringify(response));
});</code></pre>
  </div>
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/js/bootstrap.min.js"></script>
</body>
</html>