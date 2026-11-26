# 🚩 CTF Steganography Challenge: Operation Ghost Shutter

**Category:** Steganography / Forensics / Cryptography  
**Difficulty:** Beginner (★☆☆☆☆)  
**Author:** Cyber Intelligence Division  
**Target File:** `challenge_photo.jpg`

---

## 📜 Scenario

A covert surveillance drone intercepted a low-frequency radio broadcast linked to a rogue operative known as **`CipherOperative_Echo7`**. 

Intelligence reports reveal that the operative uploaded a scenic photograph from an outpost surveillance camera to an open forum. Counter-intelligence believes the operative did not alter the visible image pixels to avoid suspicion, but instead encoded critical cryptographic mission orders into the image's hidden file metadata.

Your mission is to analyze `challenge_photo.jpg`, extract the hidden cryptographic string from its metadata, and decrypt/decode it to retrieve the secret flag.

---

## 🎯 Objective

1. Download and inspect **`challenge_photo.jpg`**.
2. Locate the hidden cryptographic text embedded inside the photo's metadata.
3. Decode the **Base64** payload to uncover the secret flag.
4. Submit the flag in standard format: `ARGHYA{...}`.

---

## 💡 Hints

<details>
<summary><b>Hint 1 (Where to look)</b></summary>
Photos store more than just visual pixels. File formats like JPEG store non-pixel technical data in header segments known as <b>EXIF (Exchangeable Image File Format)</b> and <b>COM (Comment)</b> markers. Check the file properties or metadata tags.
</details>

<details>
<summary><b>Hint 2 (Tools to use)</b></summary>
You can inspect image metadata using:
<ul>
  <li><b>Windows Explorer:</b> Right-click <code>challenge_photo.jpg</code> &rarr; <b>Properties</b> &rarr; <b>Details</b> tab.</li>
  <li><b>ExifTool:</b> <code>exiftool challenge_photo.jpg</code></li>
  <li><b>CLI Strings:</b> <code>strings challenge_photo.jpg</code> (Linux) or PowerShell <code>Select-String</code></li>
  <li><b>CyberChef:</b> Load the file into CyberChef and use <i>Extract EXIF</i>.</li>
</ul>
</details>

<details>
<summary><b>Hint 3 (Decryption)</b></summary>
The hidden text is encoded using <b>Base64</b> (identifiable by alphanumeric characters ending with <code>=</code> or <code>==</code> padding). Once you extract the Base64 string, decode it using a terminal command (<code>base64 -d</code>), PowerShell, Python, or an online tool like <a href="https://gchq.github.io/CyberChef/">CyberChef</a>.
</details>

---

## 🏁 Flag Format

The flag follows the competition format:
```text
ARGHYA{...}
```
Good luck, agent!
