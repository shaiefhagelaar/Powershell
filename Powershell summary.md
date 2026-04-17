PowerShell is more than just a terminal; it is a cross-platform task automation solution made up of a command-line shell, a scripting language, and a configuration management framework. As of 2026, **PowerShell 7.6 (LTS)** is the industry standard, offering a blend of traditional command-line speed with the power of the .NET ecosystem.

Here is a breakdown of the basics and how to start scripting, based on current documentation from **Microsoft Learn** and **Eleven Forums**.

---

## 1. The Foundation: Cmdlets & Syntax
PowerShell uses **Cmdlets** (pronounced "command-lets"), which follow a strict **Verb-Noun** structure. This makes the language highly "discoverable"—if you can guess the verb and the noun, you can usually guess the command.

* **Syntax:** `Verb-Noun -Parameter Value`
* **Examples:**
    * `Get-Service`: Lists all services on your machine.
    * `Stop-Process -Name "Notepad"`: Stops the Notepad application.
    * `New-Item -Path "C:\Docs\Test.txt" -ItemType File`: Creates a new text file.

### How to Find Help
The most important commands for a beginner are the "Discovery Cmdlets":
* `Get-Command`: Lists every command available to you.
* `Get-Help`: Provides the manual for any cmdlet (e.g., `Get-Help Get-Service`).
* `Get-Member`: Shows you what you can "do" with a specific object.

---

## 2. The Core Concept: Objects, Not Text
Unlike Bash or the Command Prompt (CMD), which output strings of text, PowerShell outputs **Objects**. 

When you run `Get-Process`, you aren't just looking at text on a screen; you are looking at a live object in memory that has **Properties** (like ID or CPU usage) and **Methods** (actions like `.Kill()`).



### The Pipeline (`|`)
Because PowerShell uses objects, you can "pipe" the entire object from one command to another without needing to parse text.
> **Example:** `Get-Service | Where-Object Status -eq "Running" | Sort-Object DisplayName`
> *This gets all services, filters for only those that are running, and sorts them alphabetically.*

---

## 3. How to Script
A PowerShell script is simply a text file saved with a **`.ps1`** extension.

### Step 1: Set Your Execution Policy
By default, Windows blocks scripts for security. To allow your own scripts to run, open PowerShell as Administrator and run:
```powershell
Set-ExecutionPolicy RemoteSigned
```

### Step 2: Choose Your Editor
While you can use Notepad, the modern standard is **Visual Studio Code (VS Code)** with the **PowerShell Extension**. It provides "IntelliSense" (code completion) and real-time debugging.

### Step 3: Your First Script
Create a file named `BackupData.ps1`:
```powershell
# Define variables
$Source = "C:\SourceData"
$Destination = "D:\Backups"
$Date = Get-Date -Format "yyyy-MM-dd"

# Create a timestamped folder
$BackupPath = New-Item -Path "$Destination\$Date" -ItemType Directory -Force

# Copy files
Copy-Item -Path "$Source\*" -Destination $BackupPath -Recurse

Write-Host "Backup completed successfully on $Date!" -ForegroundColor Green
```

---

## 4. Basic Scripting Logic
* **Variables:** Always start with a `$`. (e.g., `$MyName = "Gemini"`)
* **Conditionals:**
    ```powershell
    if ($Age -ge 18) { Write-Host "Adult" } else { Write-Host "Minor" }
    ```
* **Loops:**
    ```powershell
    foreach ($File in Get-ChildItem "C:\Temp") {
        Write-Host "Processing $($File.Name)"
    }
    ```

---

## 5. Pro-Tips for 2026 (PowerShell 7.6+)
* **PSFeedbackProvider:** If you mistype a command, the shell now suggests the correct one automatically.
* **Native Chaining:** Use `&&` and `||` for conditional execution (e.g., `git pull && dotnet build`).
* **PSForEach:** In version 7.6, the intrinsic `.PSForEach()` method allows for high-performance looping over large data sets with less overhead than a standard `foreach` loop.
