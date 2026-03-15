const express = require('express');
const app = express();
const port = 3000;

// This list stores the keys currently active
let activeKeys = {}; 

// Function to create a random string
function generateRandomString(length) {
    const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
    let result = '';
    for (let i = 0; i < length; i++) {
        result += chars.charAt(Math.floor(Math.random() * chars.length));
    }
    return result;
}

// 1. Visit this URL in your browser to make a key: http://your-app.com/gen
app.get('/gen', (req, res) => {
    const newKey = "DEV-" + generateRandomString(8);
    activeKeys[newKey] = true; // Add key to the list
    
    console.log(`[SIGNAL] New Key Generated: ${newKey}`);
    res.send(`<h1>Key Generated!</h1><p>Your key is: <b>${newKey}</b></p><p>Status: One-time use only.</p>`);
});

// 2. Roblox calls this URL to check the key
app.get('/verify/:key', (req, res) => {
    const keyToCheck = req.params.key;

    if (activeKeys[keyToCheck]) {
        delete activeKeys[keyToCheck]; // ONE-TIME USE: Delete it immediately!
        res.json({ success: true, message: "Key Valid. Access Granted." });
    } else {
        res.json({ success: false, message: "Key Invalid or already used." });
    }
});

app.listen(port, () => {
    console.log(`Admin Key Server is running on port ${port}`);
});
