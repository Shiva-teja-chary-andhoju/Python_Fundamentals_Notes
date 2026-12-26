

## 📌 Running Python Files from a Shared Drive Using a Virtual Environment (venv)

> **Goal:** Run Python scripts and Jupyter notebooks stored on a network/shared drive while using your local Python virtual environment and installed libraries.
>
> **Philosophy:** Keep Python, libraries, and Jupyter installed locally on your laptop. Store only code and data on the shared drive.
> 
> ✅ Jupyter or VS Code can open files directly from the shared drive.

---

### ✅ Recommended Architecture

```text
Laptop (Local)
│
├── Python 3.11
├── Virtual Environment (myenv)
├── Installed Libraries
│   ├── pandas
│   ├── numpy
│   ├── openpyxl
│   ├── notebook
│   └── ipykernel
│
└── (Command Prompt) Jupyter Notebook / VS Code
         │
         ▼
Shared Drive (A:, S:, \\server\share)
│
├── project1
│   ├── script.py
│   ├── notebook.ipynb
│   └── data.xlsx
│
└── project2
```

Connect a shared folder (for example `\\server\sharedfolder`) to a drive letter such as `A:`, `S:`, or `Z:` so you can access it like a normal drive in File Explorer, Command Prompt, VS Code, and Jupyter.

### Method 1: Run Python Files from Shared Drive Using Command Prompt

#### 1. Activate the Virtual Environment

#### 2. Navigate to the Shared Drive

Example:
```cmd
cd /d A:\
```
or

```cmd
cd A:\
```

or

```cmd
cd "A:\Python Projects"
```



Check files:

```cmd
dir
```

---

#### 3. Run the Python File

```cmd
python script.py
```

Example:

```cmd
python ESG_Reporting.py
```

Python will use:

- Current virtual environment
- Installed packages inside the virtual environment

even though the Python file exists on the shared drive.


#### Run Without Navigating to the Folder

You can run directly:

```cmd
python "A:\Python Projects\ESG_Reporting.py"
```


### Method 2: Open Shared Drive Folder in VS Code

#### 1. Open VS Code and python files

```cmd
code .
```

or manually launch VS Code.

#### 2. Activate Environment

Open a Python file (.py)
```cmd
code myscript.py
```
Or with the full path:
```cmd
code "Z:\Projects\myscript.py"
```
Open a Jupyter Notebook (.ipynb)
```cmd
code notebook.ipynb
```

#### 3. Open Shared Drive Folder

```text
File
 └─ Open Folder
      └─ Select Shared Drive Folder
```

Example:

```text
A:\Python Projects
```


#### 4. Select the Virtual Environment

Press:

```text
Ctrl + Shift + P
```

Type:

```text
Python: Select Interpreter
```

Select:

```text
C:\Users\<username>\Desktop\AZ Python Environment\myenv\Scripts\python.exe
```


#### 5. Run Python File

Open:

```text
script.py
```

Click:

```text
Run Python File
```

or

```text
F5
```

VS Code will use the selected virtual environment.


### Using VS Code with a Virtual Environment and Files on a Network Drive

### Scenario

- Python and libraries are installed in a local virtual environment (`venv`).
- Code, notebooks, input files, and output files are stored on a network drive.
- The project files uses relative paths and expects drive starts from a specific folder structure.

### Steps

1. Map the network location to a drive letter (e.g., `A:` or `Z:`).

2. Open the **project folder** from the mapped drive in VS Code.

   Example:

   ```text
   A:\Automatic Data Preparation\Degree Days Processing
   ```

3. Open a terminal in VS Code.

4. Activate the virtual environment:

   ```cmd
   "C:\path\to\myenv311\Scripts\activate.bat"
   ```

   Verify:

   ```cmd
   where python
   python --version
   ```

5. For Python scripts, run them from the VS Code terminal after activating the virtual environment.

6. For Jupyter notebooks (`.ipynb`):
   - Install the Jupyter and Python extensions in VS Code.
   - Click **Select Kernel** in the notebook.
   - Choose the virtual environment (`myenv311`) interpreter.

7. Verify the notebook is running from the correct project folder:

   ```python
   import os

   print(os.getcwd())
   ```

   The working directory should be the project folder on the mapped drive.


### Using VS Code with Global Python and Files on a Network Drive

### Scenario

- Python and libraries are installed in a global Python installation (e.g., Python 3.11).
- Code, notebooks, input files, and output files are stored on a network drive.
- The project uses relative paths and expects a specific folder structure.

### Steps

1. Map the network location to a drive letter (e.g., `A:` or `Z:`).

2. Open the **project folder** from the mapped drive in VS Code.

   Example:

   ```text
   A:\Automatic Data Preparation\Degree Days Processing
   ```

3. Select the required Python version in VS Code:

   - Press `Ctrl + Shift + P`
   - Select **Python: Select Interpreter**
   - Choose **Python 3.11**

4. Verify the selected Python version:

   ```cmd
   where python
   python --version
   ```


5. For Python scripts, run them directly from the VS Code terminal.

6. For Jupyter notebooks (`.ipynb`):
   - Install the **Python** and **Jupyter** VS Code extensions.
   - Click **Select Kernel** in the notebook.
   - Choose the **Python 3.11** interpreter.

7. Verify the notebook is running from the correct project folder:

   ```python
   import os

   print(os.getcwd())
   ```

   The working directory should be the project folder on the mapped drive.


### Virtual Environment Not Appearing in VS Code Jupyter Kernel List

If a virtual environment (`venv`) is activated but does not appear in the Jupyter kernel list in VS Code, check the following:

### 1. Verify `ipykernel` is Installed in the Virtual Environment

Activate the virtual environment and run:

```cmd
python -m pip show ipykernel
```

If nothing is returned, install it:

```cmd
python -m pip install ipykernel
```

---

### 2. Register the Virtual Environment as a Jupyter Kernel

After activating the virtual environment:

```cmd
python -m ipykernel install --user --name myenv311 --display-name "Python (myenv311)"
```

Restart VS Code and reopen the notebook.

Click **Select Kernel** and verify that the following kernel is available:

```text
Python (myenv311)
```


### Jupyter Kernel Management & VS Code Troubleshooting

### Unregister (Remove) a Jupyter Kernel

If you registered a kernel using:

```cmd
python -m ipykernel install --user --name myenv311 --display-name "Python (myenv311)"
```

Remove it with:

```cmd
jupyter kernelspec uninstall myenv311
```

or

```cmd
python -m jupyter kernelspec uninstall myenv311
```

You will see:

```text
Kernel specs to remove:
  myenv311      C:\Users\<username>\AppData\Roaming\jupyter\kernels\myenv311

Remove 1 kernel specs [y/N\]:
```

Type:

```text
y
```

and press Enter.

---

### List All Registered Kernels

```cmd
jupyter kernelspec list
```

Example:

```text
Available kernels:
  python3     ...
  myenv311    ...
  myenv313    ...
```

Remove a specific kernel:

```cmd
jupyter kernelspec uninstall myenv311
```

---

### Remove Kernel Registration Only

Uninstalling the kernel:

```cmd
jupyter kernelspec uninstall myenv311
```

✅ Removes the kernel from Jupyter and VS Code.

✅ Does **not** delete the virtual environment.

---

### Delete the Virtual Environment (Optional)

After unregistering the kernel:

```cmd
rmdir /s /q myenv311
```

(Command Prompt)

This permanently deletes the virtual environment folder.

---

### Refresh VS Code Kernel List

After unregistering a kernel:

1. Press `Ctrl + Shift + P`
2. Run:

```text
Developer: Reload Window
```

This refreshes the available kernel list.

---

### Reinstall Jupyter Packages in a Virtual Environment

Activate the virtual environment first.

Uninstall:

```cmd
pip uninstall ipykernel jupyter-client pyzmq tornado traitlets -y
```

Install again:

```cmd
pip install ipykernel jupyter-client pyzmq tornado traitlets
```

Verify:

```cmd
python -m ipykernel --version
```

---

### Clear Jupyter Runtime Files

Close VS Code.

Navigate to:

```text
C:\Users\AShivatej\AppData\Roaming\jupyter\runtime
```

Delete all files inside the `runtime` folder.

Open VS Code again.

---

### Diagnostic Commands

Run the following from the activated virtual environment:

```cmd
python -m ipykernel --version
pip show ipykernel
pip show pyzmq
jupyter --paths
```

These outputs help identify whether the issue is related to:

1. Broken virtual environment
2. Corrupted `ipykernel` installation
3. `pyzmq` issues
4. Corporate network/security restrictions

---

### "Failed to Connect to Kernel" Troubleshooting

This usually means:

> VS Code starts the kernel but cannot communicate with it.

---

### 1. Verify pyzmq

Check:

```cmd
pip show pyzmq
```

If missing or corrupted:

```cmd
pip install --force-reinstall pyzmq
```

---

### 2. Check Firewall / Endpoint Security

Jupyter uses local host ports for communication.

Test:

```cmd
jupyter notebook
```

or

```cmd
jupyter lab
```

If a notebook opens successfully in the browser, local networking is working.

---

### 3. Clear VS Code Jupyter Cache

Close VS Code.

Delete files from:

```text
C:\Users\AShivatej\AppData\Roaming\jupyter\runtime
```

Also clear:

```text
C:\Users\AShivatej\AppData\Roaming\Code\User\globalStorage\ms-toolsai.jupyter
```

Common contents:

```text
version-xxxx
cache
mementos
settings
```

Delete everything inside the folder.

Reopen VS Code.

---

### 4. Test Kernel Outside VS Code

Activate the virtual environment and run:

```cmd
jupyter notebook
```

### Result Analysis

**If it opens successfully:**

- Jupyter is working.
- The issue is specific to VS Code.

**If it throws an error:**

- The problem is in the virtual environment or Jupyter installation.
- Review the error message for the root cause.

---

### Quick Troubleshooting Checklist

```text
☐ Verify kernel is registered
☐ Verify kernel appears in jupyter kernelspec list
☐ Verify ipykernel is installed
☐ Verify pyzmq is installed
☐ Run jupyter notebook outside VS Code
☐ Clear Jupyter runtime cache
☐ Clear VS Code Jupyter cache
☐ Reload VS Code window
☐ Reinstall ipykernel and pyzmq if needed
☐ Unregister and re-register the kernel if required
```





### 3. Verify VS Code is Using the Correct Virtual Environment

Run the following command in the activated terminal:

```cmd
python -c "import sys; print(sys.executable)"
```

The output should point to the virtual environment executable:

```text
...\myenv311\Scripts\python.exe
```


### 4. Verify Required VS Code Extensions

Ensure the following extensions are installed:

- Python (Microsoft)
- Jupyter (Microsoft)

---

### 5. Reload VS Code

Press:

```text
Ctrl + Shift + P
```

Run:

```text
Developer: Reload Window
```

Then reopen the notebook.

---

### 6. Check Available Jupyter Kernels

Run:

```cmd
jupyter kernelspec list
```

Expected output:

```text
python3
myenv311
```

If `myenv311` is not listed, the kernel registration did not succeed.

---

### Relative Paths with Network Drives

If the code uses relative paths such as:

```python
df.to_excel(os.path.abspath(BASE_FOLDER_PATH + '/../../Data Structure/Input Tables/footfall_data.xlsx'))
```

and the project is opened from a mapped network drive (e.g., `Z:`), the path resolution starts from the project folder (`BASE_FOLDER_PATH`).

Example:

```text
Z:\Data Structure\Automatic Data Preparation\Degree Days Processing
```

Relative path:

```text
../../Data Structure/Input Tables/footfall_data.xlsx
```

Resolves to:

```text
Z:\Data Structure\Input Tables\footfall_data.xlsx
```

> **Note:** Always open the project folder from the mapped network drive in VS Code. Relative paths are resolved from the project folder, not from the Python installation or virtual environment location.

---

### Method 3: Launch Jupyter Notebook in Shared Drive


Activate venv:

Launch Jupyter from the shared drive:

```cmd
A:
cd "A:\Python Projects"

jupyter notebook
```

or

```cmd
jupyter lab
```

---

### Result

Jupyter opens and shows:

```text
A:\Python Projects
```

You can directly open:

```text
project.ipynb
```

or create new notebooks in the shared drive.

---


### Jupyter Notebook Slow on Share Drive?

If Jupyter Notebook is slow when accessed through the web interface and opening files from a shared drive, use **VS Code** instead.

### Steps

1. Open VS Code and Open Command Prompt in VS Code and activate venv.
2. Navigate to the project folder:
   ```cmd
   cd "A:\ProjectFolder"
   ```
3. Open python file:
   ```cmd
   code file.ipynb
   ```
4. Run the `.ipynb` file cells one by one in VS Code by connecting kernel to python of that venv.

### Benefits

- Faster file access
- Better notebook performance
- Improved responsiveness
- Easier navigation of shared drive files

**Recommended:** Keep Python, Jupyter, and your virtual environment on the local machine, and access only the required data files from the shared drive.

### Method 4: Launch Jupyter from Anywhere

You do not need to be inside the shared folder.

Example:

```cmd
jupyter notebook --notebook-dir="A:\Python Projects"
```

or

```cmd
jupyter lab --notebook-dir="A:\Python Projects"
```

Jupyter starts directly in that folder.

---

### Register Your Virtual Environment as a Jupyter Kernel

Install:

```cmd
pip install ipykernel
```

Register:

```cmd
python -m ipykernel install --user --name py311 --display-name "Python 3.11"
```

Verify:

```cmd
jupyter kernelspec list
```

Example:

```text
Available kernels:

python3
py311
```

---

### Select Kernel Inside Notebook

In Jupyter:

```text
Kernel
 └─ Change Kernel
      └─ Python 3.11
```

In VS Code:

```text
Top Right Corner
 └─ Select Kernel
      └─ Python 3.11
```

This ensures code runs using your venv libraries.

---

### Running Files When Drive Letter Is Not Available

Sometimes a link opens but the drive letter is not mounted.

Check mapped drives:

```cmd
net use
```

Example output:

```text
Status       Local     Remote

OK           A:        \\server\share
```

If the drive is missing:

```cmd
net use A: \\server\share
```

or access the UNC path directly:

```cmd
\\server\share\Python Projects
```

---

### Check Which Python Is Running

#### Python Version

```cmd
python --version
```

#### Python Location

```cmd
where python
```

Expected:

```text
C:\Users\<username>\Desktop\AZ Python Environment\myenv\Scripts\python.exe
```

---

