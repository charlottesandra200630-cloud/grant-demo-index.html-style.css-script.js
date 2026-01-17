# Grant web  
  
<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <title>Personal Grant Program (Demo)</title>  
  <link rel="stylesheet" href="style.css">  
</head>  
<body>  
  
<header>  
  <h1>Personal Grant Assistance Program</h1>  
  <p class="disclaimer">  
    ⚠️ This website is fictional and for demonstration purposes only.  
  </p>  
</header>  
  
<section>  
  <h2>Grant Approval List (Demo)</h2>  
  <table>  
    <thead>  
      <tr>  
        <th>Name</th>  
        <th>Status</th>  
        <th>Grant Amount</th>  
      </tr>  
    </thead>  
    <tbody id="grantList">  
      <tr>  
        <td>James Carter</td>  
        <td class="approved">Approved (Demo)</td>  
        <td>$5,000</td>  
      </tr>  
      <tr>  
        <td>Linda Matthews</td>  
        <td class="approved">Approved (Demo)</td>  
        <td>$5,000</td>  
      </tr>  
      <tr>  
        <td>Robert Allen</td>  
        <td class="pending">Pending Review</td>  
        <td>—</td>  
      </tr>  
      <tr>  
        <td>Sophia Green</td>  
        <td class="pending">Pending Review</td>  
        <td>—</td>  
      </tr>  
    </tbody>  
  </table>  
</section>  
  
<section>  
  <h2>Submit New Grant Application (Demo)</h2>  
  <form id="applicationForm">  
    <input type="text" id="name" placeholder="Full Name" required>  
    <input type="email" id="email" placeholder="Email Address" required>  
    <textarea id="reason" placeholder="Reason for Grant Request" required></textarea>  
    <button type="submit">Submit Application</button>  
  </form>  
  <p id="confirmation"></p>  
</section>  
  
<script src="script.js"></script>  
</body>  
</html>  
  
body {  
  font-family: Arial, sans-serif;  
  background: #eef1f5;  
  padding: 20px;  
}  
  
header {  
  background: #2b4fd8;  
  color: white;  
  padding: 20px;  
  border-radius: 6px;  
}  
  
.disclaimer {  
  font-size: 0.9em;  
  color: #ffe0e0;  
}  
  
section {  
  background: white;  
  margin-top: 20px;  
  padding: 20px;  
  border-radius: 6px;  
}  
  
table {  
  width: 100%;  
  border-collapse: collapse;  
}  
  
th, td {  
  padding: 12px;  
  border-bottom: 1px solid #ddd;  
}  
  
.approved {  
  color: green;  
  font-weight: bold;  
}  
  
.pending {  
  color: orange;  
  font-weight: bold;  
}  
  
form input, form textarea {  
  width: 100%;  
  padding: 10px;  
  margin: 10px 0;  
}  
  
button {  
  background: #2b4fd8;  
  color: white;  
  border: none;  
  padding: 10px 15px;  
  cursor: pointer;  
  border-radius: 4px;  
}  
  
button:hover {  
  background: #1f3bb3;  
}  
  
document.getElementById("applicationForm").addEventListener("submit", function(e) {  
  e.preventDefault();  
  
  const name = document.getElementById("name").value;  
  
  const newRow = document.createElement("tr");  
  newRow.innerHTML = `  
    <td>${name}</td>  
    <td class="pending">Submitted (Demo)</td>  
    <td>—</td>  
  `;  
  
  document.getElementById("grantList").appendChild(newRow);  
  
  document.getElementById("confirmation").textContent =  
    "Application submitted successfully. Status: Pending Review (Demo).";  
  
  this.reset();  
});  
