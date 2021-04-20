In order to get a local version of your database up onto Heroku you will need to create a backup file for it, then upload it somewhere there is a public URL for that backup. Then you tell Heroku to restore it's database off of that backup.
1. Create a dump file locally using the command

    `$ pg_dump -Fc --no-acl --no-owner -h localhost -U $(dbuser) $(dbname) > db.dump`

2. Upload db.dump to AWS S3 using the command 

    `$ aws s3 cp db.dump s3://$(s3_bucket_name)`

3. Generate a signed URL

    `$ aws s3 presign s3://%(s3_bucket_name)/db.dump`

4. Then run the following Heroku cli command

    `$ heroku pg:backup:restore '$(s3_presigned_url)' DATABASE_URL`

     -Note: I (Asa) have to run this command with --app leagueboard at the end, you might have to too

After confirming the restore, wait a couple of minutes and the new database should be up and running on Herkou. Even if the Heroku cli says the restoration is done, it takes a few minutes for it to go live.

Here is the [article](https://devcenter.heroku.com/articles/heroku-postgres-import-export) from Heroku on these steps.