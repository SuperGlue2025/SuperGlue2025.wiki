# EDIT THIS IF ANYTHING CHANGES!!!

This is a step-by-step guide to installing and running Super-Glue locally.

### **1. Clone the Repository**

```bash
git clone https://github.com/SuperGlue2025/SuperGlue2025.git
cd SuperGlue
```

### **2. Set Up Backend**

#### **(1) Navigate to the Backend Folder**

```bash
cd backend
```

#### **(2) Set Up a Virtual Environment (Recommended)**

##### **Create the Virtual Environment**

```bash
python -m venv venv
```

##### **Activate the Virtual Environment**

- **For Windows (PowerShell):**

    ```bash
    .\venv\Scripts\activate
    ```

    ⚠ **If you get a "running scripts is disabled" error**, run:

    ```bash
    Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
    ```

    Then, try activating the environment again.
- **For macOS/Linux:**

    ```bash
    source venv/bin/activate
    ```

#### **(3) Install Dependencies**

```bash
pip install -r requirements.txt
```

#### **(4) Start the Backend Server**

```bash
python app.py
```

If everything is working properly, the terminal will display information similar to the following:
![image](https://github.com/user-attachments/assets/841c0ac3-fead-4aeb-8577-3ea4136c5354)

### **3. Set Up Frontend**

#### **(1) Ensure Node.js and npm are Installed**

Check if Node.js and npm are installed:

```bash
node -v
npm -v
```

If both commands display version numbers, Node.js is installed.
Otherwise, download it from the [Node.js official website](https://nodejs.org/en).

#### **(2) Navigate to the Frontend Folder & Install Dependencies**

```bash
cd ../superglue-front
npm install
```

This command will install all required dependencies from `package.json`.

#### **(3) Start the Development Server**

```bash
npm run dev
```

If everything is working properly, the terminal will display information similar to the following:
![image](https://github.com/user-attachments/assets/b0849f70-5a7f-4e80-b4a3-14a9d2ca88a9)