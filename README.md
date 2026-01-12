# 🌐 HTML5 – Beginner to Advanced Notes

This repository is created for **beginner web development students** who want to learn **HTML5 from basics to advanced** with **clear explanations and examples**.

---

## 📌 What is HTML?

**HTML (HyperText Markup Language)** is the standard language used to create web pages.  
It tells the browser **what to display and how to structure content**.

---

## 📌 What is HTML5?

**HTML5** is the latest version of HTML.  
It introduces:
- Semantic tags
- Audio & video support
- Better form controls
- Mobile-friendly structure

---

## 🧱 HTML BASIC STRUCTURE

```html
<!DOCTYPE html>
<html>
<head>
  <title>My Page</title>
</head>
<body>
  <h1>Hello HTML</h1>
</body>
</html>
```
Explanation:
<!DOCTYPE html> → Tells browser this is HTML5

<html> → Root element

<head> → Meta info (title, SEO)

<body> → Visible content

🏷️ HTML TAGS
A tag is a keyword enclosed in angle brackets.

Example:

```
<p>This is a paragraph</p>
```
```
<p > → Opening tag

</p> → Closing tag
```
🧩 HTML ELEMENTS
An element includes:

Opening tag + Content + Closing tag

Example:
```
<h1>Welcome</h1>
```
🧬 HTML ATTRIBUTES
Attributes provide extra information about elements.

Syntax:

<tag attribute="value">
  
Example:
```
<img src="image.jpg" alt="Profile Image">
```
src → image path

alt → alternate text

📝 TEXT TAGS

```
<h1>Main Heading</h1>
<p>This is a paragraph</p>
<b>Bold</b>
<i>Italic</i>
<u>Underline</u>
```
🔗 LINK TAG (```<a> ```)

```
<a href="https://google.com" target="_blank">Visit Google</a>
```
href → destination URL

target="_blank" → open in new tab

🖼️ IMAGE TAG (```<img>```)
```
<img src="photo.jpg" alt="My Photo" width="200">
```
📌 <img> is a self-closing tag

📋 LIST TAGS
Unordered List
```
<ul>
  <li>HTML</li>
  <li>CSS</li>
</ul>
Ordered List
html
Copy code
<ol>
  <li>Login</li>
  <li>Dashboard</li>
</ol>
```
📊 TABLE TAGS
```
<table border="1">
  <tr>
    <th>Name</th>
    <th>Age</th>
  </tr>
  <tr>
    <td>Rahul</td>
    <td>22</td>
  </tr>
</table>
```
🧾 FORM TAGS
```
<form>
  <input type="text" placeholder="Enter Name">
  <input type="password" placeholder="Password">
  <button>Submit</button>
</form>
```
Common Input Types:
text

email

password

radio

checkbox

submit

🧠 SEMANTIC TAGS (HTML5)
Semantic tags improve SEO & readability.

```
<header>Header</header>
<nav>Navigation</nav>
<main>Main Content</main>
<section>Section</section>
<footer>Footer</footer>
```
🎵 AUDIO & 🎬 VIDEO
```
<audio controls>
  <source src="song.mp3">
</audio>

<video controls width="300">
  <source src="video.mp4">
</video>
```
🧩 IFRAME
```
<iframe src="https://example.com" width="300"></iframe>
```
Used to embed another website or page.

🧠 META TAGS (SEO)
```
<meta charset="UTF-8">
<meta name="description" content="HTML5 Learning">
```
✨ HTML ENTITIES
```
&copy; 2026
&lt;HTML&gt;
```
Used for special symbols.

📱 RESPONSIVE IMAGE
```
<img src="image.jpg" width="100%">
```
🧪 HTML COMMENTS
```
<!-- This is a comment -->
```
Comments are not visible in browser
