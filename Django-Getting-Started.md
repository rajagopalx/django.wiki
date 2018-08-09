https://docs.djangoproject.com/en/2.1/intro/

http://www.django-rest-framework.org/


## Task: Create Django Rest API to create, read, update, delete phonebook


API: `/api/phone-book`


**GET URL: /api/phone-book/**

Response:


	[
	  {
		"id": 1,
		"phone_number": 9867565643,
		"name": "Some Name"
	  },
	  {
		"id": 2,
		"phone_number": 7387565643,
		"name": "Name 2"
	  }
	]

**POST URL: /api/phone-book/**

Request Body:

	{
	   "phone_number": 7387565643,
	   "name": "Name 3"
	}

Response Bosy:

	{
	   "id": 3,
	   "phone_number": 7387565643,
	   "name": "Name 3"
	}

**UPDATE URL: /api/phone-book/3/**

Request Body:

	{
	   "phone_number": 7387565643,
	   "name": "Modified Name"
	}

Response:

	{
	   "id": 3,
	   "phone_number": 7387565643,
	   "name": "Modified Name"
	}

**DELETE URL: /api/phone-book/3/**

Response: None