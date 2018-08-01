# Work in Progress

## Hardware
### Google Cloud Platform

- 

#### Compute Engine
![compute-engine](https://github.com/kawaijoe/explore-text-sum/blob/master/images/environment/compute_engine.PNG)

- 

#### Firewall Configuration
![firewall](https://github.com/kawaijoe/explore-text-sum/blob/master/images/environment/firewall.PNG)

- 

## Software
### Ubuntu

- Preferred over Windows

### Jupyter
![jupyter-screenshot](https://github.com/kawaijoe/explore-text-sum/blob/master/images/environment/jupyter.PNG)

- 

#### Installation & Configuration
1.

`sudo .local/bin/jupyter_notebook password`

`sudo vi .jupyter/jupyter_notebook_config.py`

```
c.Notebook.allow_password_change = True
c.NotebookApp.allow_root = True
c.NotebookApp.ip = "*"
```

`sudo .local/bin/jupyter_notebook`