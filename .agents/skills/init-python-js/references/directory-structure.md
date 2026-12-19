# Directory structure

```text
project-root/
├── docker-compose.yml 
├── .env 
├── apps/ 
│   ├── README.md
│   ├── frontend/            
│   │   ├── package.json     
│   │   ├── public/          
│   │   ├── src/             
│   │   │   ├── main.js      
│   │   │   ├── components/  
│   │   │   └── api/         
│   │   ├── tests/           
│   │   │   ├── unit/        
│   │   │   ├── ui/          
│   │   │   ├── e2e/         
│   │   │   ├── features/    
│   │   │   ├── performance/ 
│   │   │   └── allure-results/
│   │   └── Dockerfile       
│   │
│   └── backend/             
│       ├── requirements.txt 
│       ├── pytest.ini
│       ├── Dockerfile       
│       ├── app/             
│       │   ├── main.py      
│       │   ├── core/        
│       │   ├── modules/     
│       │   │   ├── users/   
│       │   │   │   ├── routers.py
│       │   │   │   ├── models.py
│       │   │   │   └── schemas.py
│       │   │   └── module-1/
│       │   │       ├── routers.py
│       │   │       ├── models.py
│       │   │       └── schemas.py
│       │   └── tasks/  
│       └── tests/
│           ├── unit/
│           ├── integration/
│           ├── ui/
│           ├── features/
│           ├── performance/
│           └── allure-results/
```
