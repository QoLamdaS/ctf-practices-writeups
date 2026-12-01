 # GDB baby step 1 (Reverse Engineering, Easy)

| Field      | Value |
|------------|-------|
| 📅 Event      | - |
| 🗂️ Category   | Reverse Engineering |
| ⭐ Points     | - |
| 👥 Solves     | 14,964 |
| ✍️ Author     | LT 'syreal' Jones |
| 👤 Solved by  | Myself solo |
| 📊 Status     | Solved |

## ⚡ TL;DR
Just read GDB Debugger kali linux basic commands especially for `info functions` and `disassmble main`.

## 🎯 Challenge
![alt text]({9B8B25BF-7D5C-430C-9A8A-B450E8DC4DB6}.png)

- 📁 Files: `debugger0_a` 
- 🌐 Service: `CyLab Security Academy website`

## 👀 First look
![alt text]({919293F4-5921-4A5A-B591-B438BCBC2471}.png)

```
$ wget https://challenge-files.cylabacademy.net/library/03b038548e2a34973bde05a78fadc1f09467a1d03ffbfb9e4b48bd44e87c0e70/debugger0_a
$ cat debugger0_a
$ strings debugger0_a
```

## 🛑 Dead ends
- I have no idea how to use GDB Debugger on Kali Linux. I’m a noob hehehe.

## 💡 Solution
### Step 1: 
First, check that GDB Debugger is already installed on Kali Linux/webshell.
`sudo apt update && sudo apt install -y gdb gcc` 

### Step 2: 
Open the challenge file ` strings debugger0_a`

### Step 3:
Start the GDB command and then type `info functions`

### Step 4:
Then type gdb `disassemble main`  and look the keyword of “eax”, $0x86342 which translated to decimals is “549698”. That’s the flag. END.

## 🚩 Flag
`academy{549698}`  

## 🧠 Lessons learned
- Read the basic commands of the GDB debugger on Kali Linux first.

## 📚 References
- You may check for my Google Docs version = https://docs.google.com/document/d/1nhJCbL06oI0h1FlJgTVKNq_GtID0Ar91W1JHFsIYPUM/edit?usp=sharing

