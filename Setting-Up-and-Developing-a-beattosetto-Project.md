## Preface
In this page, we'll guide you through the setup process of a **beattosetto** project. In addition, we also provide various information that will be of use in developing your project. Finally, feel free to contact the developers if you have any questions!

**Note:** For Windows users, replace `/` in paths with `\`. 

## Python Requirements
We recommend Python version `3.9.x` for the best compatibility. Below are all of the modules used by **beattosetto**.
| Module | Version |
| --- | --- |
| Django | 3.2.9 |
| python-decouple | 3.5 |
| gunicorn | 20.1.0 |
| psycopg2-binary | 2.9.1 |
| coverage | 6.1.1 |
| pillow | 8.4.0 |
| rurusetto-allauth | 0.45.0 |
| django-crispy-forms | 1.13.0 |
| random-username | 1.0.2 |
| django-admin-interface | 0.17.3 |
| django-social-share | 2.2.1 |
| django-taggit | 1.5.1 |

## Starting Development
### Step 1: Cloning the Repository
There are two ways to go about it, one being downloading as a zip file and the other being cloning via git command line. We will guide you through the latter method since the former is pretty straight forward (download and extract files).

Navigate to your desired directory, then clone the **beattosetto** repository by entering the following command into your git command line:
```
git clone https://github.com/beattosetto/beattosetto.git
```

### Step 2: Setting Up the Environment
First and foremost, we need to create a virtual environment for this project. We will use virtualenv in this case.

Install virtualenv by running as a global package via this command:
```
pip install virtualenv
```

Then navigate to `.../beattosetto` and run the following command:
```
virtualenv [virtual environment name]
```

Now that you have your virtual environment set up, you can now activate the virtual environment by running either one of the following commands:

**Mac OS/Linux**
```
source [virtual environment name]/bin/activate
```

**Windows**
```
[virtual environment name]/Scripts/activate
```

After activating the virtual environment, to install all the required modules run the following command:
```
pip install -r requirements.txt
```

And that's all for Python. Now for Django, we have a tiny setup to do and we're golden.

### Step 3: Running the Server
Use this template for your project's environment file:
```
SECRET_KEY = 
DEBUG = True
ALLOWED_HOSTS = 127.0.0.1

OSU_OAUTH_CLIENT_ID = 
OSU_OAUTH_CLIENT_SECRET = 
OSU_API_V1_KEY = 
``` 
Place the `.env` in `...\beattosetto\beattosetto` (The directory that contains `manage.py`)

Before running the server we have to migrate the database using the following command:
```
python manage.py migrate
```

Now try running the server! Run the command below:
```
python manage.py runserver
```

## The osu! API
**beattosetto** makes use of **osu! API V1**. If you want the website to be fully functional you'd need a key to said API. <br/>
Note that you need an osu! account to gain access to a key, **osu! account can only be create through the game itself**.

To get a key for **osu! API V1** follow this link and its instructions: https://osu.ppy.sh/p/api <br/>
For information about **osu! API V1** check out the official documentation: https://github.com/ppy/osu-api/wiki <br/>

In addition, **beattosetto** also uses **OAuth API** to connect **beattosetto** account with **osu!** account. To gain access you need to take following steps:
1. Assuming that you've already created your osu! account, select your profile picture then settings. If you're already logged in, take the shortcut here: https://osu.ppy.sh/home/account/edit
2. Enter an application name.
3. Enter a Callback URL which is: `http://[Your domain name or loopback IP with port]/accounts/osu/login/callback/`

### Link summary
| Link Information | Link |
| --- | --- |
| Request an **osu! API V1** key | https://osu.ppy.sh/p/api |
| **osu! API V1** documentation | https://github.com/ppy/osu-api/wiki |
| Request an **OAuth API** key | https://osu.ppy.sh/home/account/edit |

## rurusetto-allauth
The `rurusetto-allauth` is a fork of `django-allauth` and was written by **HelloYeew**. The purpose of this library is to extend the ability of `django-allauth` with the osu! OAuth. The links to these modules' repositories can be found below:
| Module | Link |
| --- | --- |
| rurusetto-allauth | https://github.com/Rurusetto/rurusetto-django-allauth |
| django-allauth | https://github.com/pennersr/django-allauth |

## Dummy User
We've provided you a dummy user with the following credentials:
| Username | Password |
| --- | --- |
| Dummy | BadPassword123* |

To use it you first have to load it into your database using the following commands:
```
python manage.py loaddata beattosetto/fixtures/users
```
