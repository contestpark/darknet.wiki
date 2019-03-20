# YOLO를 사용하여 신호등 인식 하기 for Ubuntu

## 1. 사전 작업
YOLO를 설치하기에 앞서, 필요한 프로그램을 먼저 설치해야 합니다.
* gcc
* CUDA(선택): 학습시킬때 gpu를 사용하려면 필요
* cudnn(선택)
* Open CV(선택): 동영상에서 사물 인식을 시키려면 필요

적어도 YOLO를 다운받고 make하기 전에 필요한 프로그램을 다운받아야 오류가 나지 않습니다.


> **※ 주의 ※**
>
> 나중에 사용할 프로그램인 Yolo_mark와 YOLO는 아직까지 OpenCV4를 지원하지 않습니다.
웬만하면 3.x버전으로 다운받아 주세요.


***

## 2. YOLO v3 다운 및 설치
설치하고자 하는 프로그램을 용도에 맞게 모두 설치하셨다면 다음 명령어를 통해 YOLO를 다운 받습니다.

```
git clone https://github.com/pjreddie/darknet
```
압축을 풀어주고 darknet폴더에 들어가면 Makefile이 있습니다.
사용하고자 하는 프로그램의 숫자를 1로 바꿔줍니다

> ex) Open CV, CUDA, cudnn을 사용하고자 하는 경우
> ```
> GPU=1
> CUDNN=1
> OPENCV=1
> OPENMP=0
> DEBUG=0
> ```

설정을 마치면 저장을 하고 Makefile이 있는 darknet 폴더에서 make를 합니다.

```
cd darknet
make
```
YOLO의 설치는 모두 끝났습니다.

configuration file들은 /cfg 폴더에 모두 들어가 있습니다.

참고: [https://pjreddie.com/darknet/yolo/](https://pjreddie.com/darknet/yolo/)

***

## 3. 사진 및 동영상 예제
예시를 위해 pre-trained weight file을 받아봅니다.
```
wget https://pjreddie.com/media/files/yolov3.weights
```
### (1) 사진

이제 configuration 파일, 예제 가중치(weight)를 가지고 detection을 해보겠습니다.

사진을 가지고 detect 하는 것은 OpenCV를 필요로 하지는 않습니다.

```
./darknet detect cfg/yolov3.cfg yolov3.weights data/dog.jpg
```
YOLO에서는 detection의 threshold값을 바꿀 수 있는데, YOLO의 기본적인 설정값은 0.25입니다.

> threshold값을 0.2로 바꾸려면
> ```
> ./darknet detect cfg/yolov3.cfg yolov3.weights data/dog.jpg -thresh 0.2
> ```
> 으로 놓으면 됩니다.
> 이 경우 컴퓨터가 이 물체가 무엇일 확률이 20% 이상이다 라고 판단한 것만 출력하게 됩니다.

### (2) 동영상
동영상을 가지고 detect 하는 것은 OpenCV를 필요로 합니다. 따라서 사진만 가지고 detection 할 경우 OpenCV가 굳이 필요하지는 않지만(Yolo_mark는 필요...?) 동영상(녹화된 동영상 및 실시간 웹캡)을 detect할 경우 꼭 OpenCV를 설치해야 합니다.

* 실시간 웹캠을 사용할 경우
```
./darknet detector demo cfg/coco.data cfg/yolov3.cfg yolov3.weights
```

* 녹화된 영상을 사용할 경우
```
./darknet detector demo cfg/coco.data cfg/yolov3.cfg yolov3.weights 비디오_파일_주소
```

***

## 4. 데이터 만들기

***

## 5. 데이터 학습시키기

***

## 6. 학습된 데이터로 detect해보기