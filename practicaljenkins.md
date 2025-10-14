## Creation of nodes :

<img width="1027" height="492" alt="image" src="https://github.com/user-attachments/assets/13d04715-8e37-47ae-9602-dfa489b87739" />

## Label is IMP : (name it well)

<img width="1858" height="832" alt="image" src="https://github.com/user-attachments/assets/4801dd08-c17d-413c-addd-b8b2ffb271b2" />

  Host : IP of Agent 
  credential : Agent ki key 
  master private key paste to jenkins master 
  chmod 700 ~/.ssh
  chmod 600 ~/.ssh/authorized_keys


  ## credential 

 <img width="1246" height="751" alt="image" src="https://github.com/user-attachments/assets/fbcfa62d-da28-4f32-9e52-d88fd2c14150" />

 <img width="1200" height="647" alt="image" src="https://github.com/user-attachments/assets/8f24e8b1-96f9-465c-8d5c-dfe4d3a5b421" />

<img width="1662" height="645" alt="image" src="https://github.com/user-attachments/assets/d7fd110b-7d33-43cc-9db3-b68f609c5f3d" />

## After creation 0f NODE you have to add public key in the jenkins-agent. 

GO to the democicid (job pipeline you made) change something in pipeline and build after that . 
go to the jenkins agent --> /home/ubuntu/ --> workspace folder will be created where you can find the folders(whatever name you given is created)

<img width="948" height="418" alt="image" src="https://github.com/user-attachments/assets/35541ee0-2c00-4d81-88e8-d52270142009" />

## Making another pipeline for a django-notes-app 
## Testing pipeline :
````
pipeline for that :
pipeline{
    agent { label "vinod"}
    stages{
        stage("code"){
            steps{
                echo "this is cloning code"
            }
        }
        
        stage("build"){
            steps{
                echo "this is building a code"
            }
        }
        stage("Test"){
            steps{
                echo "this is testing a code"
            }
        }
        stage("deploy"){
            steps{
                echo "this is deploying a code"
 
            }
        }
    }
}

````
````
pipeline{
    agent { label "vinod"}
    stages{
        stage("code"){
            steps{
                echo "this is cloning code"
                git url: "https://github.com/kirandhurve18/django-notes-app.git" , branch: "main"
                echo "git clone successfull"
            }
        }
        
        stage("build"){
            steps{
                echo "this is building a code"
            }
        }
        stage("Test"){
            steps{
                echo "this is testing a code"
            }
        }
        stage("deploy"){
            steps{
                echo "this is deploying a code"
                
            }
        }
    }
}
````
<img width="1738" height="202" alt="image" src="https://github.com/user-attachments/assets/423150ea-268b-46de-a163-ea4c2a0a3f73" />

## deploy step 
````
pipeline{
    agent { label "vinod"}
    stages{
        stage("code"){
            steps{
                echo "whoami"
                echo "this is cloning code"
                git url: "https://github.com/kirandhurve18/django-notes-app.git" , branch: "main"
                echo "git clone successfull"
            }
        }
        
        stage("build"){
            steps{
                echo "this is building a code"
                sh "docker build -t notes-app:latest ."
            }
        }
        stage("Test"){
            steps{
                echo "this is testing a code"
            }
        }
        stage("deploy"){
            steps{
                echo "this is deploying a code"
                sh "docker run -d -p 8000:8000 notes-app:latest"
                
            }
        }
    }
}
````





