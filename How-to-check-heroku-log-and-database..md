- How to check heroku log and database with command.

heroku logs --app mcamp     ----> check log.

heroku pg:psql --app mcamp  ----> connect to postgresql

heroku pg:reset DATABASE --app mcamp    ----> reset heroku database

heroku run bundle exec rake db:migrate --app mcamp  ---> db migration 

Thank you and regards.

Mike
