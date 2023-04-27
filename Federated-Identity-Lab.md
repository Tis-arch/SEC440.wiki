In this lab we explore OAuth 2 and do some magic with AWS.

(If I get it working on time.)

## OAuth via Github

Under Settings>Developer Settings, we can create an OAuth Application in Github. We are given by default: A public Client ID and a Client Secret which should be guarded like a private key. We also need to specify the home URL and callback URL for where it will be hosted.

## Flask App Setup

We will be creating a Flask web app to run under the venv module for Python 3. A sudo apt-get update should be run beforehand to make sure we have the libraries to pull from.

To get it set up, we'll need some packages. In the terminal on your machine:
```
sudo apt-get update
sudo apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev
sudo apt install python3.10-venv
pip3 install virtualenvwrapper
```

We'll also need to customize the Flask app so it works properly. Firstly, we shall make this so we can navigate to the web app properly.

![image](https://user-images.githubusercontent.com/71024428/230802984-264fdaa5-a3c5-4092-9742-56add9c8aaaa.png)

Next, we need to create the app. In a file called webapp.py, we can use [this](https://requests-oauthlib.readthedocs.io/en/latest/examples/real_world_example.html#real-example) as a good base.

That file we created earlier, the json with the secrets, is so the secrets won't be in this uploaded web app. We can import the variables from creds.json with the following.

![image](https://user-images.githubusercontent.com/71024428/230806170-44c57cff-bb06-4390-8ad7-11d43c1198a4.png)

And at the bottom block, we change the code around a bit to use SSL.

![image](https://user-images.githubusercontent.com/71024428/230807094-fe85b6af-b8b3-4776-b7e9-b912d044692a.png)

All of these together make a functional and secure OAuth App (as long as we open ports.) This is what everything should look like once you activate the virtual environment and run the app through Python.

![image](https://user-images.githubusercontent.com/71024428/234962023-80bb0bc1-baaf-45c1-9876-cfd3c47caaf7.png)


