# c0d3.com Signup / Login Workflow

c0d3.com needs a way to interact with users, sign the users for GitLab and MatterMost service, and a way to track their progress through the curriculum.

## Purpose

The purpose of this document is to layout the flow of the signup / login workflow

### Signup

![Signup Form](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F3c23a290-11b0-4399-b9fb-724edbfafa78%2FScreen_Shot_2020-01-08_at_9.59.43_PM.png?table=block&id=87ea5277-af17-4f85-b684-817ea4b49431&width=2550&cache=v2)

Inputs:

- Full Name
- Username
  - lowercase, alphanumeric, > 2 characters
- Email
  - valid email format. using HTML5 RegEx
- Password
  - min length of 6 characters
- Confirm Password
  - verify it matches password

Validation:

- Debounced request to server to check availability for **username** and **email**

### Login Form

### Server Validation

1. /register
