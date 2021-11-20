# ⚡The CosmicFashion API.🗃

[![License](https://poser.pugx.org/nabcellent/laravel-kyanda/license)](https://github.com/Nabcellent/laravel-kyanda/blob/master/LICENSE.md)

***

## Querying User Details

The [`CosmicFashion`](https://cosmicfashion.nosterlab.com/) API includes specific details about the user without their purchase
history. The details can be accessed based on a date/ time, items purchased, last
login time, account creation etc...

* NB - Accessing user details requires you to have an access token or api key.

How to access the user details:

### List of all users

* In order to register yourself as an api user (Assuming you aren't a customer or admin in the App), you require the
  following details:
    * First name *
    * Last name *
    * Username (<i>optional</i>)
    * Email address *
    * Gender *
    * Password *
* Endpoint - `/auth/register`
* Method - `POST`
    * [Registration Example Request](https://raw.githubusercontent.com/Nabcellent/CosmicFashion/master/public/images/wiki/registration.png)

#### NB - After registration take note of the api key provided.

<hr>

### Login

* This is only required if you need an access key.
    * Grant type (For now only `password` is allowed as the value)
    * Username - Provided during registration(Use email if you did not specify a username).
    * Password
  ####   * All are required
* Endpoint - `/auth/login`
* Method - `POST`
    * [Login Example Request](https://raw.githubusercontent.com/Nabcellent/CosmicFashion/master/public/images/wiki/login.png)

*************

