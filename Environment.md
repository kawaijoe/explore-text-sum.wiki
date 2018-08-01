# Work in Progress

## Hardware
### Google Cloud Platform

- Primarily used for training models.
- Free $300 trial credits.
- Great for creating scalable servers with high CPU count.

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
1. Install Jupyter

   `sudo pip install jupyter`

2. Generate configuration file

   `sudo .local/bin/jupyter_notebook --generate-config`

3. Configure Jupyter

   `sudo vi .jupyter/jupyter_notebook_config.py`

Edit the following fields in the configuration file:

```
c.Notebook.allow_password_change = True
c.NotebookApp.allow_root = True
c.NotebookApp.ip = "*"
```

4. Change password of Jupyter notebook

   `sudo .local/bin/jupyter_notebook password`

5. Run Jupyter notebook

   `tmux`

   `sudo .local/bin/jupyter_notebook`
