<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Application Form</title>
  <link rel="stylesheet" href="main.css" />
  <style>
    /* Basic styles for the form */
    form {
      max-width: 480px;
      margin: 20px 0;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    input, textarea {
      padding: 10px;
      border-radius: 8px;
      border: 1px solid #ccc;
      font-size: 1rem;
      width: 100%;
      box-sizing: border-box;
    }
    button {
      padding: 10px 14px;
      border-radius: 8px;
      background: #0b5ed7;
      color: white;
      font-weight: 700;
      border: none;
      cursor: pointer;
      transition: 0.3s;
    }
    button:hover {
      background: #008bb5;
    }
    .form-status {
      font-weight: 700;
      color: green;
      display: none;
    }
  </style>
</head>

<body>
  <main>
    <h1 id="about">HOSPITAL DETAILS</h1>
    <button id="theme-toggle">Toggle Dark Mode</button>

    <section>
      <h2>About Hospitality</h2>
      <div class="wrapper">
        <p class="jsr">
          Hospitality is the art of providing a warm and welcoming environment for guests.
          It involves making them feel comfortable, cared for, and valued.
          It also includes anticipating guests’ needs and meeting them with kindness and generosity.
        </p>
        <img src="image.png" alt="beach Image">
      </div>
    </section>

    <h3>Subjects</h3>
    <ul class="container">
      <li>Web Application</li>
      <li>Biochemistry</li>
      <li>Anatomy</li>
      <li>Human Biology</li>
      <li>Electronics</li>
    </ul>

    <!-- CONTACT FORM -->
    <section id="contact">
      <h2>Contact Me</h2>
      <form id="contactForm">
        <input type="text" name="name" placeholder="Your Name" required />
        <input type="email" name="email" placeholder="Your Email" required />
        <input type="text" name="subject" placeholder="Subject" required />
        <textarea name="message" rows="5" placeholder="Your Message" required></textarea>
        <button type="submit">Send Message</button>
        <p id="formStatus" class="form-status">Message sent successfully!</p>
      </form>
    </section>
  </main>

  <footer>
    <p>&copy; 2025 Fathima Aayisha</p>
    <p>
      Follow me on 
      <a href="https://twitter.com" target="_blank">Twitter</a>
    </p>
  </footer>

  <script>
    const form = document.getElementById('contactForm');
    const statusMsg = document.getElementById('formStatus');

    form.addEventListener('submit', (e) => {
      e.preventDefault();

      // Simple client-side validation (HTML required fields already handle this)
      const name = form.name.value.trim();
      const email = form.email.value.trim();
      const subject = form.subject.value.trim();
      const message = form.message.value.trim();

      if(name && email && subject && message) {
        statusMsg.style.display = 'block';
        statusMsg.style.color = 'green';
        statusMsg.textContent = 'Message sent successfully!';
        form.reset();
      } else {
        statusMsg.style.display = 'block';
        statusMsg.style.color = 'red';
        statusMsg.textContent = 'Please fill in all fields correctly.';
      }
    });
  </script>
</body>
</html>