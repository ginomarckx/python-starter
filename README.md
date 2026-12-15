# Python starter project

A minimal Python application with automated tests using pytest.

## Getting started in VS Code

1. Open this project folder in Visual Studio Code.
2. Install the recommended Python extension if prompted.
3. Open the Command Palette (`Ctrl+Shift+P` on Windows/Linux or `Cmd+Shift+P` on macOS).
4. Select **Python: Create Environment**, choose **Venv**, and select your Python interpreter. Select `requirements.txt` if prompted to install dependencies.
5. If needed, use **Python: Select Interpreter** to select the project's `.venv` environment.
6. Open a new integrated terminal. If pytest was not installed when creating the environment, run:

   ```sh
   python -m pip install -r requirements.txt
   ```

## Run the application

```sh
python src/main.py
```

You should see `Hello, world!`.

## Run the tests

Open the Testing view in VS Code (the beaker icon) and select **Run All Tests**. The repository is configured to discover pytest tests automatically. You can also run tests in the terminal:

```sh
python -m pytest
```

## Start using Git

If this folder is not already inside a Git repository, open the terminal in the project folder and run:

```sh
git init -b main
git add .
git commit -m "Initial Python starter project"
```

If you already have a Git repository, copy the starter files into its root instead, then commit the changes there. Do not initialize a nested repository.
