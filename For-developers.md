### Dev
    - Build with 
    ```shell
    $ python3 -m build
    ```
    - Upload to PyPI with:
    ```shell
    $ python3 -m twine upload dist/*
    ```
    - You might need
    ```shell
    $ python3 -m pip install --upgrade twine
    ```