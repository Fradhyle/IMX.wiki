프로젝트 `settings.py`의 MIDDLEWARE 상수(List)에 `django.middleware.locale.LocaleMiddleware`를 입력해야 한다.  
입력할 위치는 SessionMiddleware 뒤, CommonMiddleware 앞에 와야 한다.  
만약 CacheMiddleware도 사용한다면, CacheMiddleware보다는 앞에 와야 한다.  
그러나 Cache 관련 Middleware의 종류가 여러 가지인 관계로, Django 문서를 참고하여 위치를 조절해야 한다.  
즉, CacheMiddleware를 제외하고 아래와 같은 구성을 가져야 한다.  

```Python
MIDDLEWARE = [
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.locale.LocaleMiddleware",
    "django.middleware.common.CommonMiddleware",
]
```