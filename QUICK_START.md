# ConsentClear - Quick Start Guide

## 🚀 Getting Started (30 seconds)

### The App is Already Running!
```
✅ Dev Server: http://localhost:5173/
✅ Status: Running and watching for changes
✅ Hot Reload: Enabled (edits refresh instantly)
```

**Just open http://localhost:5173 in your browser to see it live.**

---

## 🧪 Test the Application (2-5 minutes)

### **Step 1: Staff Setup Screen**
1. View title: "ConsentClear" 
2. See dropdown with 2 procedures:
   - "Orthopedics: Broken Arm Surgery"
   - "General Surgery: Appendectomy"
3. Select one → "Hand Device to Patient" button enables
4. Click the button

### **Step 2: Patient Walkthrough (Clause 1)**
1. Progress bar shows "Step 1 of 4"
2. See original medical jargon in amber box
3. Read simplified explanation (large text)
4. Try "Read Aloud" button (if browser supports Web Speech API)
5. Answer the comprehension question:
   - Select WRONG answer → Shows correct answer
   - Select CORRECT answer → Green success ✓
6. Click "Continue"

### **Step 3: Try Flagging (Clause 2)**
1. Progress bar shows "Step 2 of 4"
2. Click "I Don't Understand" button instead of answering
3. Clause gets flagged for doctor
4. Moves to Clause 3

### **Step 4: Signature**
1. Progress bar shows "100% complete"
2. Draw your signature in the gray box
3. Once signed, "Complete Consent" button enables
4. Click to proceed

### **Step 5: Final Summary**
1. ✅ Section shows clauses you understood (with checkmarks)
2. 🚩 Section shows flagged clause (marked for discussion)
3. Your signature image displays
4. Click "Print Document" to see print preview
5. Click "Return to Home" to start over with next patient

---

## 📁 File Locations

### Source Code
```
c:\ce_dept\src\
├── App.jsx                 ← Main logic
├── components\
│   ├── StaffSetup.jsx
│   ├── WalkthroughCard.jsx
│   ├── SignaturePad.jsx
│   └── FinalSummary.jsx
└── data\
    └── templates.json      ← Surgical procedures
```

### Configuration
```
c:\ce_dept\
├── tailwind.config.js      ← Colors & styling
├── vite.config.js          ← Build config
├── package.json            ← Dependencies
└── README.md               ← Full documentation
```

---

## 🛠 Common Commands

### Development
```bash
npm run dev          # Start dev server (already running)
npm run build        # Create production build
npm run preview      # Preview production build
```

### Stop Dev Server
```
Press CTRL+C in the terminal
```

### Restart Dev Server
```bash
npm run dev          # Starts fresh
```

---

## 🎨 Customization Examples

### Change Surgery Templates
Edit `src/data/templates.json`:
```json
{
  "templates": [
    {
      "id": "cardiology_bypass",
      "name": "Cardiology: Bypass Surgery",
      "description": "Coronary artery bypass graft",
      "clauses": [
        // ... add 4 clauses as shown in templates.json
      ]
    }
  ]
}
```

### Change Colors
Edit `tailwind.config.js`:
```javascript
colors: {
  clinical: {
    50: '#f9fafb',
    // ... change these hex codes
  },
  accent: {
    blue: '#0084ff',   // Change primary color
    green: '#00d084',  // Change success color
  }
}
```

### Change Button Text
Edit component files, e.g., `StaffSetup.jsx`:
```jsx
<button>Hand Device to Patient</button>  // Change this text
```

Then save → Page auto-refreshes with changes.

---

## 🐛 Troubleshooting

### "Cannot find module" errors?
```bash
npm install
npm run dev
```

### Port 5173 already in use?
```bash
netstat -ano | findstr :5173        # Find process
taskkill /PID [PID] /F              # Kill it
npm run dev                         # Restart on port 5173
```

### Styles not showing?
1. Check browser console for errors
2. Clear browser cache (Ctrl+Shift+Delete)
3. Hard refresh (Ctrl+Shift+R)
4. Restart dev server

### Print button doesn't work?
- Use browser keyboard shortcut: `Ctrl+P` or `Cmd+P`
- Print to PDF instead of printer if no printer available

### Read Aloud not working?
- Check browser console for errors
- Some browsers require HTTPS (not localhost)
- Try different browser (Chrome usually best)

---

## 📱 Testing on Different Devices

### Desktop Browser
```
Just navigate to http://localhost:5173/
```

### Tablet/Phone (Same Network)
```bash
# Find your computer's IP
ipconfig                           # Windows
ifconfig                           # Mac/Linux

# On tablet/phone, visit:
http://[YOUR_IP]:5173
# Example: http://192.168.1.100:5173
```

### Mobile Device (Different Network)
```bash
# Expose to network
npm run dev -- --host

# Share URL from terminal output
# Or use ngrok: npx ngrok http 5173
```

---

## 🎯 What to Test

| Feature | How to Test |
|---------|------------|
| **Template Selection** | Select different procedures, see name change |
| **Comprehension Gate** | Answer questions correctly and incorrectly |
| **Read Aloud** | Click button, hear text spoken |
| **Flagging** | Click "I Don't Understand", see in summary |
| **Signature** | Draw, sign, clear, sign again |
| **Progress Bar** | Watch fill as you progress through clauses |
| **Print** | Click "Print Document", see print preview |
| **Responsive Design** | Resize browser, see layout adjust |
| **Mobile** | Test on actual tablet/phone |

---

## 📊 Application Architecture

```
┌─────────────────────────────────────┐
│         App.jsx (State)             │
│  - currentView (staff/walkthrough..)│
│  - currentTemplate (surgical proc)  │
│  - flaggedClauses (array)           │
└──────────────┬──────────────────────┘
               │
      ┌────────┼────────┐
      │        │        │
      ▼        ▼        ▼
   StaffSetup  WalkthroughCard  SignaturePad  FinalSummary
   (temp sel)  (Q&A gate)       (signature)   (summary)
```

---

## 🔒 Privacy Note

**Current Version**: No data is saved or sent anywhere
- ✅ Signature exists only in your browser memory
- ✅ No internet requests made
- ✅ All data lost on page refresh

**Production Version** would need:
- Backend database (HIPAA compliant)
- Secure data transmission (HTTPS)
- Data retention policy
- Audit logging

---

## 📚 Code Examples

### Adding a New Clause
```javascript
// In templates.json
{
  "id": "clause_5",
  "originalJargon": "Medical terminology here...",
  "simplifiedText": "Easy explanation...",
  "question": "Test question?",
  "options": ["Right Answer", "Wrong 1", "Wrong 2"],
  "correctAnswerIndex": 0  // Index of correct answer
}
```

### Changing Comprehension Logic
```javascript
// In WalkthroughCard.jsx
const handleAnswerSelect = (index) => {
  if (isAnswerCorrect === null) {
    setSelectedAnswer(index);
    const correct = index === clause.correctAnswerIndex;
    setIsAnswerCorrect(correct);
    
    // Add custom logic here
    if (correct) console.log("Correct!");
  }
};
```

---

## 📞 Need Help?

### Check Documentation
1. **README.md** - Overall project overview
2. **IMPLEMENTATION_GUIDE.md** - Technical details
3. **PROJECT_SUMMARY.md** - Launch checklist

### Browser Developer Tools
```javascript
// In browser console, inspect state:
// You can check React DevTools for component state

// Check what's happening:
// F12 → Console tab → Look for errors/messages
```

### Common Issues & Fixes
```
Issue: Blank white screen
Fix: Hard refresh (Ctrl+Shift+R), restart dev server

Issue: Buttons not responding
Fix: Check for JavaScript errors in console (F12)

Issue: Styling looks wrong
Fix: Clear cache, restart dev server, check tailwind.config.js

Issue: Signature not capturing
Fix: Try different browser, check console errors
```

---

## ✨ Features Cheat Sheet

| Feature | Shortcut | Browser Support |
|---------|----------|-----------------|
| **Read Aloud** | Button (or Web Speech API) | Chrome, Edge, Safari |
| **Print** | "Print Document" or Ctrl+P | All browsers |
| **Signature** | Touch/stylus on canvas | All touch devices |
| **Progress Bar** | Automatic | All browsers |
| **Flag Clause** | "I Don't Understand" button | All browsers |

---

## 🚀 Ready to Deploy?

### Step 1: Build
```bash
npm run build
# Creates /dist folder with optimized code
```

### Step 2: Deploy
```bash
# Option A: Vercel (Easiest)
npx vercel

# Option B: Netlify
npm run build && netlify deploy --prod --dir=dist

# Option C: Any static hosting
# Upload /dist folder contents
```

---

## 📋 Before You Start...

✅ Node.js installed (v16+)  
✅ npm installed  
✅ Dev server running (http://localhost:5173)  
✅ Modern browser (Chrome, Edge, Firefox, Safari)  
✅ This guide ready  

---

## 🎉 You're All Set!

Open **http://localhost:5173** and start testing ConsentClear!

**Questions?** Check the documentation files or examine the component code directly.

---

**Happy Consenting!**  
*Team 404: Jargon Not Found*  
April 2026
