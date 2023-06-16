*Prereqs: Python 3.6 or later, git*
1. `git clone https://github.com/shayanpg/zoetrope.git`
2. Navigate to project directory (`cd zoetrope`)
3. `pip install virtualenv`
4. `virtualenv venv`
5. `source venv/bin/activate` (Linux/MacOS) OR `source venv/Scripts/activate` (Windows)
6. `pip install -r requirements.txt`
    * if this fails, install packages individually using pip
7. Create a `.env` file with the following variables ([guide](https://pypi.org/project/python-dotenv/) for python-dotenv):
    * DEBUG = 1
    * ZOE_SECRET_KEY
      * generate a value using `django.core.management.utils.get_random_secret_key`
    * GMAIL_PASS
      * contact maintainer (include what OS you are running)
    * Request API Key from maintainer or <a href='https://developers.google.com/maps/documentation/geocoding/get-api-key'>create your own</a> and assign to the following variables:
      * GOOGLE_SV_KEY
      * GOOGLE_MAPS_KEY
      * Note: Create a single key with the Geocoding API, Maps JavaScript API, and Street View Static API enabled, then reuse it for both variables above.
    * Use <a href='https://erangad.medium.com/upload-a-remote-image-to-s3-without-saving-it-first-with-python-def9c6ee1140'>this guide</a> to get values for the following variables:
      * AMAZON_S3_BUCKET_NAME
      * AMAZON_S3_ACCESS_KEY_ID
      * AMAZON_S3_SECRET_ACCESS_KEY
8. Create a database:
    1. `python3 manage.py makemigrations`
    2. `python3 manage.py migrate`
9. Run development server (`python3 manage.py runserver`)
10. Go to link specified in terminal