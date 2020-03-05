## 1. 필요한 라이브러리 설치

```sh
pip install pytest
pip install xdist
```

### 1-1. 라이브러리 설명
* **pytest**
> 파이썬 단위테스트 프레임워크 <br/>
unittest가 아닌 Pytest를 적용한 이유는 테스트 병렬수행을 지원하고,  <br/>
Java TestNG처럼 Capability값들을 파라미터화 해서 던지는 방식(parametrize라고 하는듯)을 쓸수 있어서 편해보여서임.

* **xdist**
> pytest 분산 테스트 플러그인 <br/>
아래의 커맨드를 입력하면 분산환경에서 동시에 여러디바이스를 제어할수 있음. <br/>
커맨드가 아닌 IDE자체 Runner에서 Argument넘겨서 실행하면 편할거같은데..찾아봐야겠음

```sh
pytest -n {실행하려고하는 CPU의 수}
```

## 2. 스크립트 작성
파이썬 파일을 생성하여 아래와 같이 스크립트 작성. <br/>
테스트를 위해 실물 디바이스 2대(갤럭시 S10, Pixel 3)에서 Chrome앱을 실행하고 10초간 대기하는 시나리오로 작성함.

```python
pytest_test_shin.py

# -*- coding: utf-8 -*-
import pytest
from appium import webdriver
import time

@pytest.mark.parametrize("udid, systemPort", [
    ("RF8M512ASVM", "8000"),
    ("8BSX1EF7A", "8100"),
]
                         )
def test_sum(udid, systemPort):

    capabilities = {
        'platformName': 'Android',
        'deviceName': 'Genymotion Cloud PaaS',
        'appPackage': 'com.android.chrome',
        'appActivity': 'com.google.android.apps.chrome.Main',
        'udid':udid,
        'systemPort': systemPort,
        'automationName': 'UiAutomator2',
        'noReset': True,
    }
    url = 'http://localhost:4723/wd/hub'
    driver = webdriver.Remote(url, capabilities)

    try:
        time.sleep(10)
    finally:
        driver.quit()
```

# 3.스크립트 실행
스크립트 디렉토리로 이동한 뒤 아래의 커맨드를 입력하여 테스트 실행 (동시에 2대에서 스크립트를 수행할 경우)

```sh
pytest -n 2 pytest_test_shin.py
```

## 4.동작 확인
 2개의 디바이스에서 스크립트가 동시에 수행되고 아래와 같이 Pass메시지가 출력되면 OK! 
![2020-01-22_18h08_43](https://user-images.githubusercontent.com/25470405/75940515-a56fd680-5ed0-11ea-90dc-7562e18605ae.png)


### 참고자료: 
* Running parallel tests with Appium <br/>
https://docs.genymotion.com/paas/7.0/17_Appium.html#pre-requisites

* unittest vs pytest<br/>
https://www.bangseongbeom.com/unittest-vs-pytest.html