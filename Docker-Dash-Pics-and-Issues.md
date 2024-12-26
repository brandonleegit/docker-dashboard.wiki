## Images of the Dashboard
 
Your directory structure will look similar to the following: 

![directory structure](https://github.com/user-attachments/assets/42c6ff4a-ed6d-4b92-9fbd-1cbaee6e0c2d)

![docker dashboard](https://github.com/user-attachments/assets/68a29537-03a7-4095-be19-266f94763001)
![searching for a specific container and viewing logs](https://github.com/user-attachments/assets/10e72df5-a6e3-495f-940c-a02818d46d2c)


## Known issues

Currently, when you spin the container, while it is initially running the script to pull the docker metrics, it will show a 403 forbidden error if you immediately browse to the site. This is due to Nginx trying to do a directory browse since it doesn't have the first seed of the metrics page. This will go away and display once the script initially finishes.

![forbidden](https://github.com/user-attachments/assets/5da96bb6-4eb8-4cdd-80c2-d1d5da7c7f80)

