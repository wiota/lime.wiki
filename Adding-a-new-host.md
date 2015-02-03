Instructions for adding a new host to Facade:

# Assumptions:

1. The host is http://example.com and is currently in staging at http://example.lime.wiota.co;
2. We are not using DNSimple nor do we own the domain;
3. We are not handling email

# Steps:

1. Add the following DNS entries:

| Type          | Name             | Content                    |
| ------------- | ---------------- | -------------------------- |
| URL           | example.com      | http://www.example.com     |
| CNAME         | www.example.com  | facade-wiota.herokuapp.com |

2. Add the full hostname to Heroku. On the page https://dashboard.heroku.com/apps/facade-wiota/settings, under "Domains", add "www.example.com" 

3. Update the hostname in the Host entry in the production DB. For now, this is done by hand. Should be changed from "example.lime.wiota.co" to "www.example.com". (The template can also be changed, if the symlinks for templates was done correctly, or if the file exists)

4. Wait for DNS to resolve!