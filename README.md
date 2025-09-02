# task27
1) Запустил 2 интсанса и через kubespray установил k8s <br>
<img width="910" height="358" alt="image" src="https://github.com/user-attachments/assets/f7ffac47-4639-4aca-aee9-e23194bf7775" /> <br>

<img width="598" height="103" alt="image" src="https://github.com/user-attachments/assets/6a8b734c-4c6c-4ab8-ba4b-835877bdf05c" /> <br>

2) Перекинул свою структуру, закинул свой конфиг(ищзмененный в configmap) и добавил пробы <br>

configmap.yaml: <br>
```
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-nginx-config
  namespace: my-namespace
data:
  default.conf: |
    server {
        listen 80 default_server;
        listen [::]:80 default_server;

        root /var/www/html;
        index index.html index.htm index.nginx-debian.html;
        server_name _;

        location / {
            try_files $uri $uri/ =404;
        }

        location /image {
            alias /var/www/image/;
            index image.jpeg;
        }

        location /music {
            alias /var/www/music/;
            index music.mp3;
            try_files $uri $uri/ =404;
            add_header Content-Disposition "attachment";
        }
    }
```

<br>

service.yaml: <br>
```
apiVersion: v1
kind: Service
metadata:
  name: my-nginx-service
  namespace: my-namespace
spec:
  type: NodePort
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30000
  selector:
    app: my-nginx
```

<br>

deployment.yaml: <br>
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-nginx-deployment
  namespace: my-namespace
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-nginx
  template:
    metadata:
      labels:
        app: my-nginx
    spec:
      containers:
      - name: my-nginx
        image: vazik1910/my-nginx
        ports:
        - containerPort: 80
        volumeMounts:
        - name: nginx-config
          mountPath: /etc/nginx/conf.d/default.conf
          subPath: default.conf
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 15
          periodSeconds: 5
        startupProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 0
          periodSeconds: 10
      volumes:
      - name: nginx-config
        configMap:
          name: my-nginx-config
```
<br>

Итог: <br>
<img width="677" height="380" alt="image" src="https://github.com/user-attachments/assets/fb2a3508-3731-4635-827d-b624d36fbf26" /> <br>

<img width="835" height="388" alt="image" src="https://github.com/user-attachments/assets/dcd84c00-0ec4-47d1-9b1e-12c309131f6d" /> <br>

<img width="975" height="167" alt="image" src="https://github.com/user-attachments/assets/2c91da99-7bb4-4d15-94ca-ee1bd426cedf" /> <br>



   

                                                                                                                                  






