# Bit-O-Asm-4 (Reverse Engineering, Easy)

| Field      | Value |
|------------|-------|
| 📅 Event      | - |
| 🗂️ Category   | Reverse Engineering |
| ⭐ Points     | - |
| 👥 Solves     | 12,769 |
| ✍️ Author     | LT 'syreal' Jones |
| 👤 Solved by  | Myself solo |
| 📊 Status     | Solved |

## ⚡ TL;DR
Convert the given Assembly code to C language code by asking an AI chatbot.

## 🎯 Challenge
![alt text]({D21F00B6-B0FF-4A40-B55A-E59EFA146D7A}.png)

- 📁 Files: `disassembler-dump0_d.txt`
- 🌐 Service: `CyLab Security Academy website` 
## 👀 First look
![alt text]({BC96A358-52C5-43B1-A299-4D461CB9A4CB}.png)

```
$ wget https://challenge-files.cylabacademy.net/library/b14a53c80d0f28fa842055ab567694917ef71b9f466545c3597aa8940284e212/disassembler-dump0_d.txt
cat disassembler-dump0_d.txt
```

## 🛑 Dead ends
- N/A

## 💡 Solution
### Step 1:
Actually, I’m a bit lazy here hehehe. So I’m asking Gemini AI Chatbot to convert x86_64 Assembly code to direct proper C language code.
Link Gemini AI Chatbot = https://share.gemini.google/x1O63JrWOgTz

### Step 2: {what this step achieves}
Read the translated Assembly code to C and then calculate the “eax” first condition of if-else statement.

```{c}
#include <stdio.h>

int main(int argc, char *argv[]) {
    int val = 0x9fe1a; // 654874 in decimal

    if (val > 0x2710) { // 0x2710 is 10000 in decimal
        val -= 0x65;    // 0x65 is 101 in decimal
    } else {
        val += 0x65;
    }

    return val; // Returns the result via EAX
}
```
![alt text]({36339487-3C07-4950-AE13-CBE0FB4DCF1B}.png)

## 🚩 Flag
`academy{654773}`  

## 🧠 Lessons learned
- Utilize AI wisely for productivity.

## 📚 References
- Link Gemini AI Chatbot = https://share.gemini.google/x1O63JrWOgTz
- You can check for my Google Docs version = https://docs.google.com/document/d/1NaOIeCRvhCooyoDG-7ls3kBS-Tvyl57ce3pIbiu_Xkg/edit?usp=sharing

