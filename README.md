# kub








1.deployment.yaml:

apiVersion: apps/v1
kind: Deployment
metadata:
  name: registration-app-deployment
  labels:
    app: registration-app
spec:
  replicas: 2  
  selector:
    matchLabels:
      app: registration-app
  template:
    metadata:
      labels:
        app: registration-app
    spec:
      containers:
      - name: registration-app-container
        image: renuka1163/registration-app:latest
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 8080  


2. service.yaml:

apiVersion: v1
kind: Service
metadata:
  name: registration-app-service
spec:
  selector:
    app: registration-app
  ports:
    - protocol: TCP
      port: 80            
   targetPort: 8080  
type: NodePort


kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get pods
 kubectl get deployments 
 kubectl get svc

kubectl port-forward svc/registration-app-service 8095:80


//registration

<!DOCTYPE html>
<html>
<head>
    <title>Registration Form</title>
</head>
<body>
    <h2>Registration Form</h2>

    <form action="/register" method="POST">
        Name:
        <input type="text" name="name" required><br><br>

        Email:
        <input type="email" name="email" required><br><br>

        Password:
        <input type="password" name="password" required><br><br>

        <button type="submit">Register</button>
    </form>

   </body>
</html>

//login


<!DOCTYPE html>
<html>
<head>
    <title>Login Form</title>
</head>
<body>
    <h2>Login Form</h2>

    <form action="/login" method="POST">
        Email:
        <input type="email" name="email" required><br><br>

        Password:
        <input type="password" name="password" required><br><br>

        <button type="submit">Login</button>
    </form>

   </body>
</html>



# Use official Nginx image
FROM nginx:alpine

# Copy registration.html into the default Nginx html folder
COPY src/ /usr/share/nginx/html/


# Expose port 80
EXPOSE 80


FROM eclipse-temurin:17-jdk
WORKDIR /app
COPY Main.java .
RUN javac Main.java
CMD ["java", "Main"]

FROM python:3.10-slim
WORKDIR /app
COPY Main.py .
CMD ["python", "Main.py"]



FROM node;20
WORKDIR /app
COPY Main.js .
EXPOSE 3000
CMD ["java", "Main.js"]


docker build -t login-app .
docker run --rm login-app
docker run -d -p 8080:80 --name container_name login-app
docker login
docker tag login-app yourusername/login-app:latest
docker push yourusername/login-app:latest










