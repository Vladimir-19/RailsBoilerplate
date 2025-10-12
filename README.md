# README

- Ruby version: 3.4.7 (2025-10-08)
- Rails version: 8.0.3

ROR request/response cycle:

1. The browser makes a request for the URL http://localhost:4001.
2. The request hits the Rails router in config/routes.rb. The router recognizes the URL and sends the request to the controller.
3. The controller receives the request and processes it.
4. The controller passes the request to the view.
5. The view renders the page as HTML.
6. The controller sends the HTML back to the browser for you to see.

- STEPS TO START A ROR PROJECT:

  1. Init ROR app in your local terminal:
     - $ rails new MySite
     - $ cd MySite
     - $ bundle install //to boot up the server -> http://localhost:4001
  2. Create github repo with the same name
     -> do not add READ ME
     -> see step by step how to connect and push you peoject to GitHub.

     BUILD CONTROLLER: $ rails generate controller Pages

- Configuration

- Database creation

- Database initialization

- How to run the test suite

- Services (job queues, cache servers, search engines, etc.)

- Deployment instructions

- ...
