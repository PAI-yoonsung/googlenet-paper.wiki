# Going deeper with convolutions

## Abstract

이 논문에서는 ILSVRC14 에서 우승한 `인셉션`이라는 깊은 합성곱 신경망 구조를 소개할 것입니다.
해당 구조는 신경망 내부의 컴퓨팅 리소스를 효율적으로 사용한다는 특징을 갖고 있으며, 이를 통해 신경망의 깊이와 너비는 증가시키면서 계산에 필요한 자원은 그대로 유지하는 것이 가능했습니다. 품질 최적화를 위해, 구조적인 결정들은 Hebbian 원칙과  multi-scale processing 의 직관성을 기반으로 이루어집니다.(?)

우리가 특별히 ILSVRC14 에 제출한 구조는 GoogLeNet 이라고 불리우며, `22개의 레이어`를 갖고 있고, classification 과 detection 영역에서 평가를 받았습니다.

## 1 Introduction
지난 3년 동안, 딥 러닝의 발전, 더 정확히는 합성곱 신경망의 발전으로 인해, image recognition 과 object detection 기술은 엄청난 발전 페이스를 보여왔습니다. 여기서 주목할 점은, 이 과정이 단순히 더 강력한 하드웨어, 더 큰 데이터 셋, 더 큰 모델에 의해 야기된 것이 아닌 새로운 아이디어, 알고리즘, 발전된 신경망 구조에 의해 주로 일어났다는 것입니다.

ILSVRC 2014의 탑 앤트리들 사이에서 같은 컴피티션의 detection 을 목적으로한 classification 데이터셋 외의 새로운 출처의 데이터들은 사용되지 않았습니다.(?)

ILSVRC 2014 에 제출된 GoogLeNet 은 2년전의 우승 모델인 Alexnet 보다 12배 적은 파라미터를 갖고 있지만, 훨씬 정확합니다. object detection 에서의 가장 큰 이득은, 깊은 신경망이나 큰 모델들의 활용에서만 온 것이 아닌, 같은 딥러닝 구조와 전통적인 컴퓨터 비전의 시너지(ex. R-CNN 알고리즘)로부터 비롯되었다는 점입니다.

또 한 가지 주목할 만한 점은, 모바일과 임베디드 컴퓨팅의 발전으로 알고리즘의 효율성이 중요해졌다는 사실입니다. 이 논문에서는, 딥러닝 구조의 디자인을 단순히 고정된 값이나 정확도 수치에 대한 것만 제공하기 보다는 이러한 요소도 고려하였습니다.

이 논문에서, 우리는 컴퓨터 비전을 위한 효율적인 깊은 신경망 구조, `인셉션`에 대해 집중할 것입니다. 또한 이 논문에서는 단어 "깊은" 이 두 가지 의미를 갖게 됩니다. 1. 인셉션 모듈의 형태 내부의 새로운 레벨의 조직(?) 2. 네트워크의 깊이

## 3 Motivation and High Level Considerations



## Dictionary
* propose: 제공하다, 제안하다 / to offer or suggest a possible plan or action for other people to consider:
* The main hallmark: 주요 특징
* utilization: the act of using something in an effective way:
* intuition: 직관 / (knowledge from) an ability to understand or know something immediately based on your feelings rather than facts:
* incarnation: a particular physical form or condition of something or someone that is changing or developing: (강신, 화신 아님)
* submission: 제출물
* traction: the fact of an idea, product, etc. becoming popular or being accepted: