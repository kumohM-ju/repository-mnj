# 오픈소스 프로젝트 실행 실습 결과 보고서
오픈소스SW 기초

## 인적 사항
학과 : 인공지능공학전공 2학년
학번 : 2025110577
이름 : 정민주
제출 일자 : 2026-12-09
GitHub : https://github.com/kumohM-ju/MyNewRepo

## 1. 문제 분석
가상환경 설정과 GPU(CUDA) 미지원 환경에서의 CPU 추론 제약을 고려해 실행 환경을 구성하고, 경량 이미지 분류 모델(mobilenetv3_large_100)로 테스트 이미지 5장의 분류 결과와 확률 분포를 검증하는 과제입니다.

## 2. 실습 목표
이번 실습은 Conda 가상환경과 pytorch-image-models 저장소 기반의 로컬 실행 환경을 구축하고, mobilenetv3_large_100 모델로 이미지 5장을 분류한 뒤 그 결과를 GitHub README.md와 PDF 보고서로 정리해 제출하는 것을 목표로 하고 있습니다.

## 3. 실습 내용

### 3-1 새로운 이름의 가상환경을 생성 (캡쳐 화면 첨부)
<img width="569" height="115" alt="image" src="https://github.com/user-attachments/assets/50e3355b-f5b1-48a3-a7a8-eec3f57d69b7" />
conda prompt로 conda study 생성

### 3-2 오픈소스 주소에서 clone 부터 다시 수행 (캡쳐 화면 첨부)
<img width="569" height="116" alt="image" src="https://github.com/user-attachments/assets/9f3ca091-6d84-4346-999f-e1f2496dbeda" />
https://github.com/huggingface/pytorch-image-models.git를 clone

<img width="569" height="101" alt="image" src="https://github.com/user-attachments/assets/22de3ac2-c6fb-433a-8d8e-21ce8c80343d" />
python환경 생성, conda activate timm로 실행

### 3-3 프로젝트 실행에 필요한 패키지들을 설치
<img width="325" height="294" alt="image" src="https://github.com/user-attachments/assets/41a37f9a-1dc1-4030-b35b-370356046e4a" />
requirements.txt 확인

<img width="569" height="259" alt="image" src="https://github.com/user-attachments/assets/f660014d-13e3-4b23-8c38-827172d90f07" />
<img width="569" height="197" alt="image" src="https://github.com/user-attachments/assets/b13c8765-da09-4177-bb1b-9062fb0beb10" />
패키지 전체 설치

### 3-4 이미지 분류 모델은 mobilenetv3_large_100을 사용
<img width="569" height="172" alt="image" src="https://github.com/user-attachments/assets/5203d15e-bad5-4b5c-985f-885c58192f52" />
이미지 파일에 추가

<img width="569" height="249" alt="image" src="https://github.com/user-attachments/assets/4cbec27c-bfe9-466c-b233-38f54a0d0ef9" />
이미지 모델 mobilenetv3_large_100를 사용

### 3-5 새로운 이미지 5개 분류 결과 보고
<img width="335" height="405" alt="image" src="https://github.com/user-attachments/assets/44ae97ce-5e92-4367-a4a6-259208dcecc8" />
<img width="467" height="431" alt="image" src="https://github.com/user-attachments/assets/f906c763-1e0a-46c6-b463-b34547951486" />

### 3-6 README.md 작성
<img width="569" height="467" alt="image" src="https://github.com/user-attachments/assets/de4f225f-ad11-42b6-8d43-eeeaa306517d" />


## 4. 실습 결과

새로운 가상환경 생성과 pytorch-image-models 저장소 복제 및 필수 패키지 설치를 완료한 뒤, mobilenetv3_large_100 모델과 CPU 추론 옵션으로 ./images 폴더의 이미지 5장(img1.jpg ~ img5.jpg)에 대해 분류를 진행하였습니다. 실행 결과 다섯 장 모두 실제 대상과 일치하는 클래스를 Top-1으로 예측하였으며, 금붕어(약 86.61%), 흑조(약 89.76%), 골든 리트리버(약 87.23%), 호랑이(약 79.58%), 자이언트 판다(약 92.96%) 등 높은 확률 값과 상세 출력 로그가 정상적으로 도출되는 것을 확인할 수 있었습니다.

파일 내용
img1.jpg,금붕어,"goldfish, Carassius auratus",86.61% (0.8661),"rock beauty (0.21%), eft (0.20%), diaper (0.19%), axolotl (0.19%)"
<img width="678" height="452" alt="img1" src="https://github.com/user-attachments/assets/3c72f6fc-58bd-49c4-9433-db7a6f281075" />

img2.jpg,흑조,"black swan, Cygnus atratus",89.76% (0.8976),"ostrich (0.25%), goose (0.19%), flamingo (0.09%), caldron (0.09%)"
<img width="250" height="300" alt="img2" src="https://github.com/user-attachments/assets/0fd52737-fa6a-4b55-b420-f51bf83e88f7" />

img3.jpg,골든 리트리버,golden retriever,87.23% (0.8723),"Labrador retriever (4.09%), Tibetan mastiff (0.70%), kuvasz (0.39%), Saint Bernard (0.34%)"
<img width="548" height="364" alt="img3" src="https://github.com/user-attachments/assets/e588e7a4-9a2e-46f7-84f9-91abcb993dfc" />

img4.jpg,호랑이,"tiger, Panthera tigris",79.58% (0.7958),"tiger cat (7.34%), jaguar (0.76%), lynx (0.54%), zebra (0.12%)"
<img width="447" height="447" alt="img4" src="https://github.com/user-attachments/assets/b3dc09eb-fcae-4c32-8dd8-a7d5ee3370e4" />

img5.jpg,자이언트 판다,"giant panda, panda, panda bear, coon bear, Ailuropoda melanoleuca",(Top-1 일치),"Eskimo dog, husky, indri, soccer ball, lesser panda, red panda"
<img width="679" height="452" alt="img5" src="https://github.com/user-attachments/assets/1e3e23db-64d7-43be-bd54-13a411ac83e7" />


상세 출력 결과
```json
{
    "img1.jpg": {
        "label": [
            "goldfish, Carassius auratus",
            "rock beauty, Holocanthus tricolor",
            "eft",
            "diaper, nappy, napkin",
            "axolotl, mud puppy, Ambystoma mexicanum"
        ],
        "prob": [
            0.8660564423,
            0.0020759066,
            0.0020453448,
            0.0019168425,
            0.0018756273
        ]
    },
    "img5.jpg": {
        "label": [
            "giant panda, panda, panda bear, coon bear, Ailuropoda melanoleuca",
            "Eskimo dog, husky",
            "indri, indris, Indri indri, Indri brevicaudatus",
            "soccer ball",
            "lesser panda, red panda, panda, bear cat, cat bear, Ailurus fulgens"
        ],
        "prob": [
            0.9296147227,
            0.0015786818,
            0.0014219781,
            0.001276564,
            0.0011591422
        ]
    }
}
```

## 5. 결과 고찰

오픈소스 저장소를 직접 내려받아 환경을 구성하고 모델로 추론을 수행하면서 프로젝트 구조와 실행 옵션을 다루는 과정을 익히게 되었습니다. 특히 어려웠던 부분은 README.md를 직접 작성해 보는 것에서 코드의 띄어쓰기나 줄 간격이 제대로 보이지 않던 점이었는데, 마크다운 문법과 코드 블록 구조를 맞추어 코드는 JSON을 사용하니 읽기 편해졌습니다. 이번 실습을 통해 오픈소스 프로젝트 실행과 README.md에 결과를 정리하는 법에 대한 자신감을 얻었습니다,
