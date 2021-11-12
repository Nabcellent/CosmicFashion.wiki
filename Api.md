# ⚡The CosmicFashion API.🗃

[![License](https://poser.pugx.org/nabcellent/laravel-kyanda/license)](https://github.com/Nabcellent/laravel-kyanda/blob/master/LICENSE.md)

***

### AUTHENTICATION

The [`CosmicFashion`](https://cosmicfashion.nosterlab.com/). API<i>{`work no longer in progress😎🔥`}</i> has been built
with three types of authentication credentials i.e:

* Api Key - Provided after registration
* Api Access token - With expiry
* Basic Auth - Username and Password

You<i>{`the API user🙂`}</i> should be able to authenticate using the following steps.

### Registration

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
* Example - [[https://github.com/USERNAME/REPOSITORY/blob/main/img/octocat.png|alt=octocat]]

#### NB - After registration take note of the api key provided.

### Login

* This is only required if you need an access key.
    * Grant type (For now only `password` is allowed as the value)
    * Username - Provided during registration(Use email if you did not specify a username).
    * Password
  #### * All are required
* Endpoint - `/auth/login`
* Method - `POST`

*************

