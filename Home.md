Step to create python virutal environment and run jupyter Notebook

Firt make sure that you are in home directory in the terminal to execute all commands below (~/)

1. Create python virtual environment of name "new"\
```$ python3 -m venv new```

2. Activate that environment\
```$ source ~/new/bin/activate```

2. Now you can install any isolated packages that won't conflict global packages\
```$ pip install numpy```

3. Run jupyter notebook of that environment\
`$ python3 -m ipykernel install --user --name=new`\
\
`$ jupyter notebook`
![image](https://github.com/user-attachments/assets/d425b12b-369d-48ff-81cb-54f401e3d9c4)

4. Deactivate account\
```$ deactivate```
