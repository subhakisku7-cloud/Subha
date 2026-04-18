# Subha<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>SK Master Video Editor</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      font-family: Arial;
      background: #0f0f0f;
      color: white;
    }

    header {
      background: black;
      padding: 15px;
      text-align: center;
      font-size: 26px;
      font-weight: bold;
      color: #ff0000;
    }

    .container {
      padding: 20px;
      text-align: center;
    }

    .upload-box {
      border: 2px dashed #ff0000;
      padding: 40px;
      margin: 20px auto;
      width: 90%;
      max-width: 400px;
    }

    input {
      margin-top: 10px;
    }

    video {
      margin-top: 20px;
      width: 90%;
      max-width: 500px;
      border-radius: 10px;
    }

    button {
      background: red;
      color: white;
      border: none;
      padding: 10px 20px;
      margin-top: 15px;
      cursor: pointer;
      font-size: 16px;
    }

    button:hover {
      background: #cc0000;
    }

    footer {
      margin-top: 30px;
      padding: 10px;
      background: black;
      text-align: center;
    }
  </style>
</head>

<body>

<header>
  🎬 SK MASTER VIDEO EDITOR
</header>

<div class="container">

  <h2>Upload Your Video</h2>

  <div class="upload-box">
    <input type="file" id="videoInput" accept="video/*">
    <br>
    <button onclick="loadVideo()">Preview Video</button>
  </div>

  <video id="videoPlayer" controls></video>

</div>

<footer>
  © 2026 SK Master | All Rights Reserved
</footer>

<script>
  function loadVideo() {
    const file = document.getElementById("videoInput").files[0];
    const player = document.getElementById("videoPlayer");

    if (file) {
      const url = URL.createObjectURL(file);
      player.src = url;
    } else {
      alert("Please upload a video first!");
    }
  }
</script>

</body>
</html>
