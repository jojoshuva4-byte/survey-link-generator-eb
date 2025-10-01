<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Survey Link Generator</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f4f4;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      margin: 0;
    }

    .container {
      width: 90%;
      max-width: 600px;
      background: #fff;
      border: 2px solid black;
      border-radius: 8px;
      padding: 20px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.2);
      text-align: center;
    }

    h1 {
      background: red;
      color: white;
      border: 2px solid black;
      padding: 10px;
      border-radius: 5px;
      margin-bottom: 20px;
    }

    .upload-section {
      margin: 20px 0;
    }

    input[type="file"] {
      padding: 10px;
      border: 1px solid #aaa;
      border-radius: 5px;
    }

    .input-list {
      display: flex;
      justify-content: space-between;
      margin: 20px 0;
    }

    .input-list input {
      flex: 1;
      margin: 0 5px;
      padding: 8px;
      border: 1px solid #aaa;
      border-radius: 5px;
    }

    .btn {
      background: red;
      color: white;
      border: 2px solid black;
      padding: 10px 20px;
      font-size: 16px;
      border-radius: 5px;
      cursor: pointer;
    }

    .btn:hover {
      background: darkred;
    }

    .output {
      margin-top: 15px;
      padding: 10px;
      border: 1px dashed black;
      border-radius: 5px;
      background: #f9f9f9;
      display: none;
      word-wrap: break-word;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Survey Link Generator</h1>

    <div class="upload-section">
      <label><b>Upload File:</b></label><br><br>
      <input type="file" id="fileUpload">
    </div>

    <div class="input-list">
      <input type="text" id="receiptNo" placeholder="Receipt No">
      <input type="text" id="salesType" placeholder="Sales Type">
      <input type="text" id="actionType" placeholder="Action">
    </div>

    <button class="btn" onclick="generateLink()">Copy All Links Generate</button>

    <div id="output" class="output"></div>
  </div>

  <script>
    function generateLink() {
      let file = document.getElementById("fileUpload").value.split('\\').pop();
      let receipt = document.getElementById("receiptNo").value;
      let sales = document.getElementById("salesType").value;
      let action = document.getElementById("actionType").value;

      let link = `Survey Generated Link:\nFile: ${file || 'No file selected'}\nReceipt No: ${receipt}\nSales Type: ${sales}\nAction: ${action}`;

      let outputDiv = document.getElementById("output");
      outputDiv.innerText = link;
      outputDiv.style.display = "block";

      // Copy to clipboard
      navigator.clipboard.writeText(link).then(() => {
        alert("Link copied to clipboard!");
      });
    }
  </script>
</body>
</html>

