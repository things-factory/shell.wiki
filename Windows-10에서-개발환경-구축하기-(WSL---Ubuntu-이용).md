# [Windows 10] WSL2 설치하기 (feat. Ubuntu)
목차
1. <a href="#what-is-wsl">개요</a>
1. <a href="#install-wsl2">WSL2 설치하기</a>
    1. <a href="#check-version-and-update">Windows 버전 확인하기 및 업데이트</a>
    2. <a href="#activate-windows-features">Windows 기능 활성화</a>
        1. <a href="#using-gui">GUI를 이용한 방법</a>
        2. <a href="#using-powershell">CLI를 이용한 방법 (Powershell)</a>
1. <a href="#set-wsl-version">WSL 버전 설정</a>
    1. <a href="#set-default-wsl-version">향후 설치할 WSL의 버전의 기본값을 설정하는 법</a>
    2. <a href="#set-installed-wsl-version">이미 설치된 WSL의 버전을 변경하는 법</a>
1. <a href="#install-released-wsl">WSL 배포판 설치</a>
    1. <a href="#install-using-ms-store">MS Store를 이용하여 기본 경로에 설치</a>
    2. <a href="#install-manually">직접 다운받아서 원하는 경로에 설치</a>
1. <a href="#run-wsl">WSL 실행하기</a>
1. <a href="#install-vscode-extension">VSCode 확장 설치하기</a>

<h2 id="what-is-wsl">WSL이란?</h2>

WSL이란 Windows Subsystem for Linux의 약자로, Windows 환경에서 Linux 운영체제의 bash shell을 이용할 수 있는 시스템이다. 한마디로, Windows에서 자체적으로 지원하는 Linux 가상머신이라고 생각하면 좋겠다.


<h2 id="install-wsl2">WSL2 설치하기</h2>

<h3 id="check-version-and-update">Windows 버전 확인하기 및 업데이트</h3>

WSL2는 OS가 Windows 10이어야 하며, OS 빌드가 18917 이상이어야 한다.

<h3 id="activate-windows-features">Windows 기능 활성화</h3>

WSL2를 사용하기 위해 필요한 Windows 10의 기능을 켜주어야 한다. 필요한 기능은 Linux용 Windows 하위 시스템과 가상 머신 플랫폼의 두 항목다.
기능을 활성화하는 방법은 두 가지가 있다.

<h4 id="using-gui">GUI를 이용한 방법</h4>

1. Windows키 + R을 눌러 실행 창 띄우기
1. optionalfeatures을 입력하고 확인을 눌러 Windows 기능 켜기/끄기 창 띄우기
1. Linux용 Windows 하위 시스템 항목과 가상 머신 플랫폼 항목에 체크표시가 되도록 설정한 뒤 확인
1. 재부팅

<h4 id="using-powershell">CLI를 이용한 방법 (Powershell)</h4>

1. Windows키 + R을 눌러 실행 창 띄우기
1. powershell을 입력한 뒤, CTRL키 + SHIFT키 + ENTER키를 눌러서 powershell을 관리자권한으로 실행
1. 다음 명령어 입력
    ```powershell
    Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
    Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform
    ```

1. 재부팅

<h2 id="set-wsl-version">WSL 버전 설정</h2>

<h3 id="set-default-wsl-version">향후 설치할 WSL의 버전의 기본값을 설정하는 법</h3>

앞으로 WSL을 설치할 때 그 버전이 WSL2가 되도록 설정하는 방법이다.

1. Windows키 + R을 눌러 실행 창 띄우기
1. powershell을 입력한 뒤, CTRL키 + SHIFT키 + ENTER키를 눌러서 powershell을 관리자권한으로 실행
1. 다음 명령어 입력
    ```powershell
    wsl --set-default-version 2
    ```

<h3 id="set-installed-wsl-version">이미 설치된 WSL의 버전을 변경하는 법</h3>

이전에 WSL1 버전으로 설치한 것을 WSL2 버전으로 업그레이드 하고싶은 경우에는, 다음의 명령어를 powershell에서 입력하면 된다.
```powershell
# 설치된 wsl 배포판의 목록과 버전을 확인
wsl -l -v

# 설치된 배포판의 버전을 WSL2로 변경하는 명령어
wsl --set-version <DISTRO> 2 # 여기서 <DISTRO>는 Ubuntu-18.04 등과 같은 배포판의 이름이다.
```

<h2 id="install-released-wsl">WSL 배포판 설치</h2>

<h3 id="install-using-ms-store">MS Store를 이용하여 기본 경로에 설치</h3>

Microsoft Store를 이용하여 설치하는 방법은 정말 엄청나게 간단하다.
1. Microsoft Store 실행 (시작 버튼을 누르시면 있다)
1. wsl 검색
1. 원하는 배포판을 찾아서 설치
1. msstore_wsl

정말 쉽다. 그런데, 이 방법에는 약간의 문제점 있다.

이렇게 설치하게 되면, %LocalAppdata%\Packages 폴더 내에 설치가 되며, 원칙적으로는 경로 변경을 할 수 없다.

만약, 임의의 경로에 WSL을 설치하고 싶다면, 다음의 방법을 참고하라.

<h3 id="install-manually">직접 다운받아서 원하는 경로에 설치</h3>

Microsoft에서는 MS Store를 이용할 수 없는 환경의 (혹은 이용하고 싶지 않은) 사람들을 위해, WSL 설치파일을 별도로 다운받아 설치하는 방법을 제공하고 있다. 여기서는 이 설치파일을 이용하여, 수동으로 설치를 진행할 것이다.

우선 설치파일을 받기 위해 Microsoft의 WSL 배포판 다운로드 페이지로 들어간다. 페이지를 좀 내리다보면 Downloading distros라는 내용과 함께 배포판 링크가 있다. 이 링크를 클릭하여 .Appx 파일을 다운받는다.

설치는 아래와 같은 순서로 진행한다.
1. 배포판을 설치하고자 하는 폴더로 다운받은 .Appx 파일을 이동시킴
1. 해당 폴더에서 powershell을 실행 (파일-Windows Powershell 열기)
1. 다음 명령어 입력
    ```powershell
    # <DISTRO>.appx의 이름을 <ANYNAME>.zip으로 변경
    Rename-Item .\<DISTRO>.Appx <ANYNAME>.zip
      
    # <ANYNAME>.zip의 압축을 해제
    Expand-Archive .\<ANYNAME>.zip
    ```


<h2 id="run-wsl">WSL 실행하기</h2>

MS Store를 통해 설치했다면, 시작메뉴에 해당 배포판을 실행하는 어플리케이션이 생겼을 것이고, 직접 원하는 경로에 설치했다면, 압축을 해제한 폴더 안에 배포판 이름으로 된 .exe 파일이 있을 것이다. 이것을 실행하면 된다.

혹은 실행 창에서 wsl이라고 입력해도 실행이 된다.
1. Windows키 + R을 눌러 실행 창 띄우기
1. wsl을 입력하고 실행

처음 실행하면 잠시간의 설치 과정을 거친 뒤, 계정명과 비밀번호를 입력하라는 내용이 나타난다. 원하는 계정명과 비밀번호를 입력하면 된다.

<h2 id="install-vscode-extension">VSCode 확장 설치하기</h2>

VSCode [원격개발확장팩](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack)를 설치한다.