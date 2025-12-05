<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>SRS – Smart Pizza Shop Automation System</title>
</head>
<body>

<h1>Software Requirements Specification (SRS)</h1>
<h2>Smart Pizza Shop Automation System Using QR and Mini Train Delivery</h2>

<hr>

<h2>1. Introduction</h2>

<h3>1.1 Purpose</h3>
<p>
This Software Requirements Specification (SRS) document defines the functional and non-functional requirements for the Smart Pizza Shop Automation System.
The purpose of this system is to automate the ordering, delivery, and payment processes within a pizza shop using QR technology and a mini robotic train.
</p>

<h3>1.2 Scope</h3>
<ul>
  <li>Scan a QR code to access the menu</li>
  <li>Place orders digitally</li>
  <li>Automatically send orders to the kitchen</li>
  <li>Receive food via an automated mini-train delivery system</li>
  <li>Scan a second QR code to view and pay the bill</li>
</ul>

<p>The system will be used by customers, kitchen staff, and shop management.</p>

<h3>1.3 Definitions, Acronyms, and Abbreviations</h3>
<ul>
  <li><b>QR</b> – Quick Response</li>
  <li><b>UI</b> – User Interface</li>
  <li><b>DBMS</b> – Database Management System</li>
  <li><b>ESP32/Arduino</b> – Microcontroller for hardware automation</li>
  <li><b>POS</b> – Point of Sale</li>
</ul>

<h3>1.4 Overview</h3>
<p>This SRS covers system features, interfaces, hardware requirements, constraints, and performance requirements.</p>

<hr>

<h2>2. Overall Description</h2>

<h3>2.1 Product Perspective</h3>
<p>The system is a combination of web technology and embedded hardware. It connects multiple modules:</p>
<ul>
  <li>QR Menu System</li>
  <li>Database Server</li>
  <li>Kitchen Order Display</li>
  <li>Mini Train Delivery System</li>
  <li>Billing & Payment System</li>
</ul>

<h3>2.2 Product Functions</h3>
<ul>
  <li>Provide digital menu via QR scanning</li>
  <li>Let customers place orders online</li>
  <li>Display or print orders in the kitchen</li>
  <li>Control an automated train for table-wise delivery</li>
  <li>Generate customer bill</li>
  <li>Accept digital payments</li>
</ul>

<h3>2.3 User Classes and Characteristics</h3>
<table border="1" cellpadding="8">
<tr>
  <th>User Type</th>
  <th>Description</th>
</tr>
<tr>
  <td>Customer</td>
  <td>Orders food, pays bill</td>
</tr>
<tr>
  <td>Kitchen Staff</td>
  <td>Views orders, prepares food</td>
</tr>
<tr>
  <td>Admin/Manager</td>
  <td>Manages menu, prices, system data</td>
</tr>
</table>

<h3>2.4 Operating Environment</h3>
<ul>
  <li>Browser-based interface for customers</li>
  <li>Web server with PHP/Node.js</li>
  <li>MySQL or Firebase database</li>
  <li>Arduino/ESP32 microcontroller</li>
  <li>Wi-Fi network for communication</li>
</ul>

<h3>2.5 Design and Implementation Constraints</h3>
<ul>
  <li>Requires stable Wi-Fi connectivity</li>
  <li>Accurate sensor placement on train track</li>
  <li>Limited processing power of microcontrollers</li>
  <li>QR codes must be easily scannable</li>
</ul>

<h3>2.6 Assumptions and Dependencies</h3>
<ul>
  <li>Customers must have a smartphone</li>
  <li>Train track layout will be fixed</li>
  <li>Payment gateway must be accessible (JazzCash/EasyPaisa)</li>
</ul>

<hr>

<h2>3. System Features</h2>

<h3>3.1 QR Menu Module</h3>
<h4>Description</h4>
<p>Customers scan a QR code placed on each table to view the menu.</p>

<h4>Functional Requirements</h4>
<ul>
  <li><b>FR1:</b> System shall generate a unique QR code for each table.</li>
  <li><b>FR2:</b> System shall display full menu with prices.</li>
  <li><b>FR3:</b> System shall allow customers to add items to the cart.</li>
  <li><b>FR4:</b> System shall allow customers to submit an order.</li>
</ul>

<h3>3.2 Order Processing Module</h3>
<h4>Description</h4>
<p>After the customer places the order, it is sent to the kitchen.</p>

<h4>Functional Requirements</h4>
<ul>
  <li><b>FR5:</b> System shall store order details in the database.</li>
  <li><b>FR6:</b> System shall notify the kitchen via display or printer.</li>
  <li><b>FR7:</b> System shall assign each order a unique order ID.</li>
</ul>

<h3>3.3 Mini Train Delivery System</h3>
<h4>Description</h4>
<p>A robotic train will deliver the prepared food to the correct table.</p>

<h4>Functional Requirements</h4>
<ul>
  <li><b>FR8:</b> Kitchen staff marks order as "Ready."</li>
  <li><b>FR9:</b> System sends table number to train controller.</li>
  <li><b>FR10:</b> Train moves to selected table via IR/RFID sensors.</li>
  <li><b>FR11:</b> Train stops for a fixed duration.</li>
  <li><b>FR12:</b> Train returns to kitchen automatically.</li>
</ul>

<h3>3.4 Billing and Payment Module</h3>
<h4>Description</h4>
<p>Customers scan a second QR code to pay the bill.</p>

<h4>Functional Requirements</h4>
<ul>
  <li><b>FR13:</b> System generates customer bill.</li>
  <li><b>FR14:</b> System allows digital payment.</li>
  <li><b>FR15:</b> System updates bill status after payment.</li>
</ul>

<h3>3.5 Admin Panel</h3>
<ul>
  <li><b>FR16:</b> Admin updates menu items.</li>
  <li><b>FR17:</b> Admin modifies prices.</li>
  <li><b>FR18:</b> Admin views statistics and logs.</li>
</ul>

<hr>

<h2>4. External Interface Requirements</h2>

<h3>4.1 User Interface Requirements</h3>
<ul>
  <li>Mobile-friendly menu</li>
  <li>Kitchen display dashboard</li>
  <li>Admin web panel</li>
  <li>Clear QR codes</li>
</ul>

<h3>4.2 Hardware Interface</h3>
<ul>
  <li>Arduino/ESP32 with sensors</li>
  <li>Motor driver (L298N)</li>
  <li>IR/RFID navigation sensors</li>
  <li>Thermal printer or LCD</li>
</ul>

<h3>4.3 Software Interface</h3>
<ul>
  <li>MySQL/Firebase database</li>
  <li>Payment gateway API</li>
  <li>Server polling for train commands</li>
</ul>

<h3>4.4 Communication Interface</h3>
<ul>
  <li>Wi-Fi (802.11) network</li>
</ul>

<hr>

<h2>5. Non-Functional Requirements</h2>

<h3>5.1 Performance Requirements</h3>
<ul>
  <li>Menu response time &lt; 2 seconds</li>
  <li>Train reaches table within predefined duration</li>
  <li>Order update latency &lt; 1 second</li>
</ul>

<h3>5.2 Security Requirements</h3>
<ul>
  <li>Secure order data storage</li>
  <li>Encrypted payments</li>
  <li>Admin authentication</li>
</ul>

<h3>5.3 Reliability</h3>
<ul>
  <li>Train runs continuously for long hours</li>
  <li>Server uptime above 95%</li>
</ul>

<h3>5.4 Maintainability</h3>
<ul>
  <li>Modular code</li>
  <li>Replaceable hardware components</li>
</ul>

<h3>5.5 Usability</h3>
<ul>
  <li>Easy menu navigation</li>
  <li>Fast payment steps</li>
</ul>

<hr>

<h2>6. System Models</h2>

<h3>6.1 Use Case Diagram</h3>
<p>Actors:</p>
<ul>
  <li>Customer</li>
  <li>Kitchen Staff</li>
  <li>Admin</li>
</ul>

<p>Use Cases:</p>
<ul>
  <li>Scan QR</li>
  <li>View Menu</li>
  <li>Place Order</li>
  <li>Prepare Order</li>
  <li>Deliver via Train</li>
  <li>Pay Bill</li>
  <li>Manage Menu</li>
</ul>

<hr>

<h2>7. Appendix</h2>
<ul>
  <li>List of hardware components</li>
  <li>List of software tools</li>
  <li>Future improvements (AI recommendations, sensors, mobile app)</li>
</ul>

</body>
</html>
