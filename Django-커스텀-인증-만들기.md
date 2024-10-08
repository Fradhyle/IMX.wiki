# Django 5.1 버전 커스텀 인증 만들기 예시
https://docs.djangoproject.com/en/5.1/topics/auth/customizing/#a-full-example

# 주의사항
1. 첫 ```python manage.py migrate```를 수행하기 전에 이용자 모델을 완성해야 한다.  
    이미 ```migrate```가 수행된 이후에는 수정할 수 없다.
2. 기존 모델에 필드를 추가하는 경우에는 ```AbstractUser```를, 아예 새로운 모델을 만들 때는 ```AbstractBaseUser```를 상속 받는다
3. ```AbstractBaseUser```를 상속 받아 이용자 모델을 만들었다면 ```BaseUserManager```를 상속 받은 이용자 모델 관리자를 만들어야 한다.  
    또한, 기존에 없던 필드를 넣은 경우 ```BaseUserManager```를 상속 받은 클래스의 ```create_user```와 ```create_superuser``` 메서드에 해당 필드를 넣어주어야 한다.
4. 배치 순서는 ```BaseUserManager```가 먼저, ```AbstractBaseUser```가 나중에 온다.