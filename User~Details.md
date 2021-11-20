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

* Endpoint - `/users`
* Method - `GET`
    * [Example Request](https://raw.githubusercontent.com/Nabcellent/CosmicFashion/master/public/images/wiki/all_users.png)
    
<hr>

### One user’s details by email or id

* Endpoint - `/users/{id or email}`
* Method - `GET`
  * [Example Request](https://raw.githubusercontent.com/Nabcellent/CosmicFashion/master/public/images/wiki/user_by_email_or_id.png)

<hr>

### List of all users by gender

* Endpoint - `/users`
* Method - `GET`
  * [Example Request](https://raw.githubusercontent.com/Nabcellent/CosmicFashion/master/public/images/wiki/user_by_email_or_id.png)

<hr>

