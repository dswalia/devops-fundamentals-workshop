# Task for Exercise 5

1. Clone this repo and create your branch named ```exercise5_<your_name>```.

2. Create Dockerfile with name ```Dockerfile.main.df``` in folder exercise5. This script should perform following tasks:
   - take base image ubuntu:220.04
   - install ```nginx```
   - replace text ```Thank you for using nginx.``` with ```Welcome to Academic Club.``` in file ```/var/www/html/index.nginx-debian.html```
   - expose port 80

3. Commit and push your branch.

## Testing

```
curl localhost:80
```
