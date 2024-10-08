# `settings.py` 입력 주의사항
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

# 코드 내 다국어 지원 관련 주의사항
각 코드에 `gettext` 또는 `gettext_lazy` 함수를 `import` 해야 한다.  
둘의 차이는 `gettext`는 코드 수정시 실시간 반영, `gettext_lazy`는 서버가 시작할 때 한번만 반영이다.  
둘 중 하나를 적절히 선택하여 `import`를 선택한다.  
- gettext를 쓸 경우  
```Python
from django.utils.translation import gettext as _
```
- gettext_lazy를 쓸 경우  
```Python
from django.utils.translation import gettext_lazy as _
```