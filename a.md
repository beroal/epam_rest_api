# Overview

This document describes a REST API for a simple issue tracker.

Users shall be able to post issues for services provided by companies.
The issue tracker is outward-facing,
that is, even if a user is not an employee of any providing company,
they shall be able to post issues.
Posting of issues shall be accessible only to authenticated users.

The administrator role shall be implemented.
An administrator shall be able to edit any data in the issue tracker.

# ER model

This API exposes the following ER model.
This ER model will be used in the description of the API.

JSON data types are used in this ER model.

The `issue_type` custom data type is a subtype of the string data type.
The `issue_type` data type consists of values `bug` and `feature`.

The `natural_number` custom data type is a subtype of the number data type.
The `natural_number` data type consists of all non-negative integer numbers.

The `positive_integer` custom data type is a subtype of the number data type.
The `positive_integer` data type consists of all positive integer numbers.

The `instant` custom data type is a subtype of the string data type.
The `instant` data type is the ISO 8601 encoding
of an instant in the UTC time zone with seconds precision.

Below is the list of entity types.
Under each entity type,
its attributes and many-to-one relationships are listed.
After the name of each attribute,
there are a colon and the data type of the attribute.

- `user`
  - `name`: string
  - `is_admin`: boolean
- `issue`:
  - `title`: string
  - `description`: string
  - `type`: `issue_type`
  - `priority`: `natural_number`
  - `author_id`: the `id` of a `user`
  - `created`: `instant`
- `comment`:
  - `issue_id`: the `id` of an `issue`
  - `author_id`: the `id` of a `user`
  - `body`: string
  - `created`: `instant`.

In addition to the attributes described above,
each entity type contains the `id` attribute of type `positive_integer`.
The `id` attribute is unique.

For each `user`, their password is stored,
but this is not shown in the ER model.

# API

The body of a request and the body of a response
shall be encoded as JSON.

The authentication scheme of the API
shall be the usual scheme involving passwords and cookies.
A client authenticates as a `user` entity.
An *administrator* is a client that is authenticated
as a `user` whose `is_admin` attribute is true.

Requests to the API are described as sections below.
For each section, its title consists of
the HTTP method and the URI pattern of a request.

When a JSON object is described, after the name of its field,
there are a colon and the data type of the field.
When the data type of a field is not described,
it is taken from the corresponding entity attribute.

## `POST` `/users`

If the body of the request is not an object containing the following fields:

- `name`
- `password`: string,

then the server shall return the following response:

- status: 400.

Otherwise:

- The server shall create a `user` with `name`.
- The server shall set the `user`'s password
  to the value of the `password` field of the request.
- The server shall return the following response:
  - status: 201
  - body: an object that contain the following fields:
    - `id` which is the `id` of the `user`.

## `PUT` `/users/$id`

If there is no `user` with `id`,
then the server shall return the following response:

- status: 404.

Otherwise, if the body of the request
is not an object containing the following fields:

- `name`
- `password`: string,

then the server shall return the following response:

- status: 400.

Otherwise, if the client is not authenticated,
the server shall returns the following response:

- status: 401.

Otherwise, if the client is not authenticated
as the `user` with `id` or as an administrator,
the server shall return the following response:

- status: 403.

Otherwise:

- The server shall write the request to the `user`.
- The server shall return the following response:
  - status: 200.

## `GET` `/users`

The server shall return the following response:

- status: 200
- body: the list of `user`s represented as objects
  ordered by `id` increasing
  (no object shall contain the `user`'s password).

## `GET` `/users/$id`

If there is no `user` with `id`,
the server shall return the following response:

- status: 404.

Otherwise, the server shall return the following response:

- status: 200
- body: the object representing the `user`
  (this object shall not contain the `user`'s password).

## `POST` `/login`

If the body of the request is not an object
containing the following fields:

- `user_id`: the `id` of a `user`
- `password`: string,

then the server shall return the following response:

- status: 400.

Otherwise, if `password` is the password of a `user`
whose `id` equals `user_id`:

- The server shall authenticate the client as the `user`.
- The server shall return the following response:
  - status: 200.

## `POST` `/issues`

If the client is not authenticated,
the server shall return the following response:

- status: 401.

Otherwise, if the body of the request
is not an object containing the following fields:

- `title`
- `description`
- `type`,

then the server shall return the following response:

- status: 400.

Otherwise:

- The server shall create an `issue` from the request.
- The server shall set the `priority` attribute of the `issue` to `0`.
- The server shall set the `author_id` attribute of the `issue`
  to  the `id` of the `user` the client is authenticated as.
- The server shall set the `created` attribute of the `issue`
  to the current time.
- The server shall return the following response:
  - status: 201
  - body: an object that contains the following fields:
    - `id` which is the `id` of the `issue`.

## `PUT` `/issues/$id`

If the client is not authenticated,
the server shall return the following response:

- status: 401.

Otherwise, if there is no `issue` with `id`,
the server shall return the following response:

- status: 404.

Otherwise, if the body of the request
is not an object containing the following fields:

- `title`
- `description`
- `type`,

then the server shall return the following response:

- status: 400.

Otherwise, if the body of the request contains
the `priority` field of improper type,
the server shall return the following response:

- status: 400.

Otherwise, if the body of the request contains the `priority` field
and the client is not authenticated as an administrator,
the server shall return the following response:

- status: 403.

Otherwise:

- The server shall write the request to the `issue`.
- The server shall return the following response:
  - status: 200.

## `DELETE` `/issues/$id`

If the client is not authenticated,
the server shall return the following response:

- status: 401.

Otherwise, if the client is not authenticated as an administrator,
the server shall return the following response:

- status: 403.

Otherwise, if there is no `issue` with `id`,
the server shall return the following response:

- status: 404.

Otherwise:

- The server shall delete each `comment`
  whose `issue_id` equals `id`.
- The server shall delete the `issue`.
- The server shall return the following response:
  - status: 204.

## `GET` `/issues`

If the request contains the `user_id` parameter
such that there is no `user` whose `id` equals `user_id`,
then the server shall returns the following response:

- status: 400.

Otherwise, if the request contains the `user_id` parameter,
then the server shall return the following response:

- status: 200
- body: the list of `issue`s whose `author_id` equals `user_id`
  ordered by `created` decreasing;
  each issue shall be represented as an object
  (no object shall contain the description of the `issue`).

Otherwise, the server shall return the following response:

- status: 200
- body: the list of `issue`s represented as objects
  ordered by `created` decreasing
  (no object shall contain the description of the `issue`).

## `GET` `/issues/$id`

If there is no `issue` with `id`,
the server shall return the following response:

- status: 404.

Otherwise, the server shall return the following response:

- status: 200
- body: the object resenting the `issue`.

## `POST` `/issues/$issue_id/comments`

If the client is not authenticated,
the server shall return the following response:

- status: 401.

Otherwise, if there is no `issue` whose `id` equals `issue_id`,
the server shall return the following response:

- status: 404.

Otherwise, if the body of the request
is not an object containing the following fields:

- `body`: string,

then the server shall return the following response:

- status: 400.

Otherwise:

- The server shall create a `comment` from the request.
- The server shall set the `issue_id` attribute of the `comment`
  to `issue_id` in the URI.
- The server shall set the `author_id` attribute of the `comment`
  to  the `id` of the `user` the client is authenticated as.
- The server shall set the `created` attribute of the `comment`
  to the current time.
- The server shall return the following response:
  - status: 201
  - body: an object that contain the following fields:
    - `id` which is the `id` of the `comment`.

## `DELETE` `/issues/$issue_id/comments/$comment_id`

If the client is not authenticated,
the server shall return the following response:

- status: 401.

Otherwise, if the client is not authenticated as an administrator,
the server shall return the following response:

- status: 403.

Otherwise, if there is no `issue` whose `id` equals `issue_id`,
the server shall return the following response:

- status: 404.

Otherwise, if there is no `comment` whose `id` equals `comment_id`,
the server shall return the following response:

- status: 404.

Otherwise:

- The server shall delete the `comment`.
- The server shall return the following response:
  - status: 204.

## `GET` `/issues/$id/comments`

If there is no `issue` with `id`,
then the server shall return the following response:

- status: 400.

Otherwise, the server shall return the following response:

- status: 200
- body: the list of `comment`s whose `issue_id` equals `id`
  ordered by `created` increasing;
  each comment shall be represented as an object.
