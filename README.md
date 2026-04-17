#  Домашнее задание по лекции "GitLab"
 1. раннер 
<img width="1580" height="1082" alt="Снимок экрана 2026-04-16 172935" src="https://github.com/user-attachments/assets/2e2dcf38-2259-47e1-87c7-c09da349fdab" />
<img width="1573" height="1113" alt="Снимок экрана 2026-04-16 172902" src="https://github.com/user-attachments/assets/a7ce62e7-b8ce-4174-bed6-5fd758be822b" />

2. код gitlab-ci.yml
   stages:
  - test
  - build

test:
  stage: test
  image: golang:1.17
  script:
    - go test ./...
  tags:
    - docker
    - cloud
    - yandex

build:
  stage: build
  image: docker:latest
  script:
    - docker build -t myapp:$CI_COMMIT_SHORT_SHA .
  tags:
    - docker
    - cloud
    - yandex
    
<img width="1570" height="1267" alt="Снимок экрана 2026-04-17 140801" src="https://github.com/user-attachments/assets/4af04643-eb53-4ee5-a7cc-29ac63190558" />
<img width="1608" height="1143" alt="Снимок экрана 2026-04-17 150314" src="https://github.com/user-attachments/assets/b985ae23-3fe6-44b9-baa8-c01f1d0ee311" />
<img width="2534" height="1145" alt="Снимок экрана 2026-04-17 150818" src="https://github.com/user-attachments/assets/d301d321-ec9f-404f-9e49-cf7f87070027" />

