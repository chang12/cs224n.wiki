# 개발 환경

Assignment 2 부터 TensorFlow 를 사용한다. `pip` 로 `tensorflow` 를 설치하는데 에러가 발생해서 **Anaconda** 를 사용하는 방법으로 틀었다.

* [Anaconda Installer Archive](https://repo.continuum.io/archive/) 페이지에서 **Anaconda3-4.3.0.1-Windows-x86_64.exe** 로 설치한다. Tensorflow 홈페이지에서 Windows 설치 가이드를 읽어보면 Python 3.5 버전만 지원한다고 한다. Anaconda 최신 버전인 4.4.0 부터는 Python 3.6 이다.
* 관리자 권한으로 Anaconda Prompt 를 실행하고, `conda create -n tensorflow python=3.5` 로 가상환경을 생성한다.
* `activate tensorflow`
* `pip install tensorflow` 로 패키지를 설치한다. [Tensorflow 홈페이지 가이드](https://www.tensorflow.org/install/install_windows) 와는 조금 다른데, 그래서 HW 가속화 관련된 warning 메시지들이 뜨는걸까?