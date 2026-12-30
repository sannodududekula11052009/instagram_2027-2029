
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mini Insta</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  background: #fafafa;
  font-family: Arial, sans-serif;
}
header {
  background: white;
  padding: 15px;
  border-bottom: 1px solid #ddd;
  text-align: center;
  font-size: 25px;
  font-weight: bold;
  color: #d62976;
}
.container {
  max-width: 500px;
  margin: 20px auto;
  padding: 10px;
}
.upload, .post {
  background: white;
  padding: 15px;
  margin-bottom: 20px;
  border: 1px solid #ddd;
  border-radius: 10px;
}
input, button {
  padding: 10px;
  margin: 5px 0;
}
input[type="text"] {
  width: 100%;
  border: 1px solid #ddd;
  border-radius: 5px;
}
button {
  background: #d62976;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}
.post img {
  width: 100%;
  max-height: 450px;
  object-fit: cover;
  margin-top: 10px;
}
.actions {
  font-size: 22px;
  cursor: pointer;
  margin-top: 10px;
}
.comment {
  color: #555;
  font-size: 14px;
}
</style>
</head>
<body>

<header>📸 Mini Insta</header>

<div class="container">

<div class="upload">
  <h3>Create a Post</h3>
  <input type="text" id="username" placeholder="Your username">
  <input type="file" id="image" accept="image/*">
  <input type="text" id="caption" placeholder="Write a caption...">
  <button onclick="createPost()">Share Post</button>
</div>

<div id="feed"></div>

</div>

<script>
function createPost() {
  const username = document.getElementById("username").value || "User";
  const imageInput = document.getElementById("image");
  const caption = document.getElementById("caption").value;

  if (!imageInput.files[0]) {
    alert("Please select an image!");
    return;
  }

  const reader = new FileReader();

  reader.onload = function(e) {
    const post = document.createElement("div");
    post.className = "post";

    post.innerHTML = `
      <h3>${username.replace(/[&<>"']/g, c => ({
        '&':'&amp;', '<':'&lt;', '>':'&gt;',
        '"':'&quot;', "'":'&#39;'
      })[c])}</h3>
      <img src="${e.target.result}">
      <div class="actions">
        <span class="like" onclick="likePost(this)">♡</span>
        <span> 💬 </span>
      </div>
      <p class="likes">0 likes</p>
      <p>${caption.replace(/[&<>"']/g, c => ({
        '&':'&amp;', '<':'&lt;', '>':'&gt;',
        '"':'&quot;', "'":'&#39;'
      })[c])}</p>
      <input type="text" placeholder="Add a comment...">
      <button onclick="addComment(this)">Comment</button>
      <div class="comment"></div>
    `;

    document.getElementById("feed").prepend(post);

    imageInput.value = "";
    document.getElementById("caption").value = "";
  };

  reader.readAsDataURL(imageInput.files[0]);
}

function likePost(element) {
  const likes = element.parentElement.nextElementSibling;
  let count = Number(likes.dataset.count || 0);

  count = element.dataset.liked === "true" ? count - 1 : count + 1;

  element.dataset.liked = count > Number(likes.dataset.count || 0) ? "true" : "false";
  likes.dataset.count = count;
  likes.textContent = count + " likes";
  element.textContent = element.dataset.liked === "true" ? "♥" : "♡";
}

function addComment(button) {
  const input = button.previousElementSibling;
  const commentBox = button.nextElementSibling;

  if (input.value.trim() !== "") {
    const p = document.createElement("p");
    p.textContent = input.value;
    commentBox.appendChild(p);
    input.value = "";
  }
}
</script>

</body>
</html>
