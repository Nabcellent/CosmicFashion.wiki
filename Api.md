Welcome to the CosmicFashion wiki!

# ⚡The CosmicFashion API.🗃

[![License](https://poser.pugx.org/nabcellent/laravel-kyanda/license)](https://github.com/Nabcellent/laravel-kyanda/blob/master/LICENSE.md)

### [`CosmicFashion's`](https://cosmicfashion.nosterlab.com/) brief documentation on how to use the API.

Before getting started, take note of the following.

* The API base URL - `https://cosmicfashion.nosterlab.com/api`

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

#### NB - After registration take note of the api key provided.

*************

### Login

