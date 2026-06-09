<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">


</head>
<body>

<div class="container">

<h1>AES Studio v2</h1>

<p>
AES Studio v2 is a complete browser-based AES Encryption and Decryption utility built
entirely using HTML, CSS, and JavaScript. The application runs fully offline and
performs all cryptographic operations locally inside the user's browser using the
Web Crypto API and custom AES implementations.
</p>

<hr>

<div class="section">
<h2>1. Project Overview</h2>

<p>
The primary objective of AES Studio is to provide developers, testers, security engineers,
API teams, and integration teams with a professional cryptographic workstation capable
of performing AES encryption and decryption operations without requiring any backend server.
</p>

<p>
All cryptographic processing happens directly within the browser. No user data, keys,
IVs, plaintext, or ciphertext are transmitted over the internet.
</p>

<ul>
<li>100% Client Side</li>
<li>Offline Operation</li>
<li>No Backend Required</li>
<li>No Data Transmission</li>
<li>Cross Platform Support</li>
<li>Single HTML File Deployment</li>
</ul>
</div>

<div class="section">
<h2>2. Core Features</h2>

<ul>
<li>AES Encryption</li>
<li>AES Decryption</li>
<li>Random Key Generation</li>
<li>Random IV / Nonce Generation</li>
<li>File Upload Support</li>
<li>File Download Support</li>
<li>Clipboard Integration</li>
<li>Dark / Light Theme</li>
<li>Keyboard Shortcuts</li>
<li>Real-time Validation</li>
<li>Advanced IV Handling</li>
<li>Offline Cryptography</li>
</ul>
</div>

<div class="section">
<h2>3. Supported AES Algorithms</h2>

<table>
<tr>
<th>Mode</th>
<th>Description</th>
</tr>

<tr>
<td>AES-ECB</td>
<td>Electronic Codebook Mode with custom implementation.</td>
</tr>

<tr>
<td>AES-CBC</td>
<td>Cipher Block Chaining with IV support.</td>
</tr>

<tr>
<td>AES-CTR</td>
<td>Counter Mode using browser native crypto.</td>
</tr>

<tr>
<td>AES-GCM</td>
<td>Authenticated Encryption with Authentication Tags.</td>
</tr>

</table>
</div>

<div class="section">
<h2>4. AES Key Management</h2>

<h3>Supported Key Sizes</h3>

<ul>
<li>AES-128 (16 Bytes)</li>
<li>AES-192 (24 Bytes)</li>
<li>AES-256 (32 Bytes)</li>
</ul>

<h3>Supported Key Formats</h3>

<ul>
<li>Plain Text</li>
<li>Base64</li>
<li>HEX</li>
</ul>

<h3>Key Features</h3>

<ul>
<li>Random Key Generator</li>
<li>Key Strength Validation</li>
<li>Format Validation</li>
<li>Length Validation</li>
<li>Clipboard Copy/Paste</li>
</ul>
</div>

<div class="section">
<h2>5. IV / Nonce Management</h2>

<p>
AES Studio provides advanced IV handling capabilities.
</p>

<h3>Supported Formats</h3>

<ul>
<li>Plain Text</li>
<li>Base64</li>
<li>HEX</li>
</ul>

<h3>Mode Requirements</h3>

<table>
<tr>
<th>Mode</th>
<th>Requirement</th>
</tr>

<tr>
<td>ECB</td>
<td>No IV Required</td>
</tr>

<tr>
<td>CBC</td>
<td>16 Byte IV</td>
</tr>

<tr>
<td>CTR</td>
<td>16 Byte Counter</td>
</tr>

<tr>
<td>GCM</td>
<td>12 Byte Nonce</td>
</tr>

</table>

<h3>IV Workflow Options</h3>

<ul>
<li>Separate IV Storage</li>
<li>Prepended IV Storage</li>
<li>Automatic IV Extraction During Decryption</li>
<li>Automatic IV Generation</li>
</ul>

</div>

<div class="section">
<h2>6. Padding Support</h2>

<table>
<tr>
<th>Padding Type</th>
<th>Status</th>
</tr>

<tr>
<td>No Padding</td>
<td>Supported</td>
</tr>

<tr>
<td>PKCS5</td>
<td>Supported (UI Option)</td>
</tr>

<tr>
<td>PKCS7</td>
<td>Supported</td>
</tr>

</table>

<p>
PKCS7 padding and unpadding are implemented using custom JavaScript functions.
</p>
</div>

<div class="section">
<h2>7. Cipher Formats</h2>

<h3>Encryption Output</h3>

<ul>
<li>Base64</li>
<li>HEX</li>
</ul>

<h3>Decryption Input</h3>

<ul>
<li>Base64</li>
<li>HEX</li>
</ul>
</div>

<div class="section">
<h2>8. File Handling</h2>

<ul>
<li>Upload Plaintext Files</li>
<li>Upload Ciphertext Files</li>
<li>Drag and Drop Support</li>
<li>Download Ciphertext Files</li>
<li>Download Plaintext Files</li>
<li>.txt File Support</li>
</ul>
</div>

<div class="section">
<h2>9. Clipboard Integration</h2>

<ul>
<li>Copy Secret Key</li>
<li>Paste Secret Key</li>
<li>Copy IV</li>
<li>Paste IV</li>
<li>Copy Ciphertext</li>
<li>Copy Plaintext</li>
</ul>
</div>

<div class="section">
<h2>10. Security Features</h2>

<ul>
<li>Uses Browser Web Crypto API</li>
<li>Uses crypto.getRandomValues()</li>
<li>No Server Communication</li>
<li>Client-Side Cryptography</li>
<li>Secure Random Key Generation</li>
<li>Secure Random IV Generation</li>
<li>AES-GCM Authentication Support</li>
<li>Authentication Tag Verification</li>
</ul>
</div>

<div class="section">
<h2>11. User Interface Features</h2>

<ul>
<li>Modern Responsive UI</li>
<li>Dark Theme</li>
<li>Light Theme</li>
<li>Real-time Counters</li>
<li>Toast Notifications</li>
<li>Advanced Settings Panel</li>
<li>Technical Details Dashboard</li>
<li>Help Documentation Section</li>
</ul>
</div>

<div class="section">
<h2>12. Keyboard Shortcuts</h2>

<table>
<tr>
<th>Shortcut</th>
<th>Action</th>
</tr>

<tr>
<td>Ctrl + Enter</td>
<td>Encrypt</td>
</tr>

<tr>
<td>Ctrl + Shift + Enter</td>
<td>Decrypt</td>
</tr>

<tr>
<td>Ctrl + K</td>
<td>Generate Key</td>
</tr>

<tr>
<td>Ctrl + I</td>
<td>Generate IV</td>
</tr>

<tr>
<td>Ctrl + L</td>
<td>Clear All</td>
</tr>

</table>
</div>

<div class="section">
<h2>13. Technical Architecture</h2>

<table>
<tr>
<th>Layer</th>
<th>Technology</th>
</tr>

<tr>
<td>Frontend</td>
<td>HTML5</td>
</tr>

<tr>
<td>Styling</td>
<td>CSS3</td>
</tr>

<tr>
<td>Logic</td>
<td>Vanilla JavaScript</td>
</tr>

<tr>
<td>Cryptography</td>
<td>Web Crypto API</td>
</tr>

<tr>
<td>Storage</td>
<td>localStorage</td>
</tr>

<tr>
<td>Files</td>
<td>FileReader API</td>
</tr>

<tr>
<td>Downloads</td>
<td>Blob API</td>
</tr>

<tr>
<td>Clipboard</td>
<td>Clipboard API</td>
</tr>

</table>
</div>

<div class="section">
<h2>14. Conclusion</h2>

<p>
AES Studio v2 is a complete enterprise-grade browser cryptography utility supporting
AES-128, AES-192, AES-256, ECB, CBC, CTR, and GCM encryption modes with advanced
IV handling, file operations, clipboard integration, authentication support,
and fully offline cryptographic processing.
</p>

<p>
The application is designed for developers, QA teams, API testing teams,
security engineers, and integration specialists who require a reliable
AES encryption/decryption workstation without any server dependency.
</p>

</div>

</div>

</body>
</html>
