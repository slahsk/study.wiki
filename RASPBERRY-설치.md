## Raspberry

[[https://www.raspberrypi.org/downloads/]]


## Image Writer
[[https://launchpad.net/win32-image-writer]]

img 파일을 micro 에 raspberry 부팅파일 만들기

## Update
업데이트 장소 목록 갱신

    sudo apt-get update

패키지 update

apt-get upgrade 사용시 os 가 맛이가는 경우 가 생겼음 차이점은 upgrade 는 기존패키지만 update 

dist-upgrade 는 그와 관련되 패키지까지 다운받고 update 

    sudo apt-get dist-upgrade

raspberry update

    sudo rpi-update

## OS 한글

    sudo apt-get install ibus
    sudo apt-get install ibus-hangul
    sudo apt-get install ttf-unfonts-core
