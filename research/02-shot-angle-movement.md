# 02. 화면 크기 · 앵글 · 카메라 움직임

출처
- StudioBinder, Types of Camera Shots (2025-02 글): https://www.studiobinder.com/blog/types-of-camera-shots-sizes-in-film/
- Google Veo 프롬프트 가이드: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide
- 그 외는 기존에 학습한 애니메이션 연출 일반 지식이며 [일반 지식]으로 표시했어요.

## 화면 크기 (작은 것 → 큰 것)
| 한글 | 영어 (프롬프트용) | 범위 | 쓰임 |
|---|---|---|---|
| 초근접 | extreme close-up (ECU) | 눈·입·소품 일부 | 아주 작은 디테일, 긴장, 강조 |
| 얼굴 | close-up (CU) | 얼굴이 화면을 채움 | 감정, 리액션, 핵심 디테일(인서트) |
| 가슴 위 | medium close-up (MCU) | 가슴 위 | 표정과 몸짓을 함께 보여줌 |
| 상반신 | medium shot (MS) | 허리 위 | 가장 흔하고 균형 잡힌 크기, 대화 컷 |
| 무릎 위 | medium full / cowboy shot | 무릎~허벅지 위 | 행동과 감정을 함께 보여줌 |
| 전신 | full shot (FS) | 머리부터 발끝 | 몸 전체 동작, 여러 캐릭터 |
| 원경 | wide / establishing shot | 캐릭터와 주변 | 장소 소개, 분위기, 고립감 |

**세로 9:16에 맞춘 판단 [일반 지식]**: 세로 화면은 가로 폭이 좁아서 전신이나 원경으로 찍으면 캐릭터가 작게 보여요. 그래서 얼굴, 가슴 위, 상반신을 중심으로 쓰고, 전신은 장소를 소개하거나 몸 개그를 보여줄 때만 써요.

## 앵글 (Veo 가이드 용어)
| 한글 | 영어 | 느낌 [일반 지식] |
|---|---|---|
| 눈높이 | eye-level shot | 공감, 대화, 중립 |
| 올려다보기 | low-angle shot | 당당함, 위압감, 과장 |
| 내려다보기 | high-angle shot | 작고 약함, 귀여움, 서러움 |
| 위에서 수직으로 | top-down / bird's-eye view | 상황 전체, 코믹한 거리감 |
| 바닥에서 | worm's-eye view | 극단적인 과장 |
| 기울이기 | dutch angle | 불안, 혼란 |
| 어깨 너머 | over-the-shoulder shot | 대화 상대와의 관계 |
| 시점 | point-of-view shot | 캐릭터가 보는 화면 |

## 카메라 움직임 (Veo 가이드 용어)
| 한글 | 영어 | 쓰임 [일반 지식] |
|---|---|---|
| 고정 | static / fixed camera | 기본. 대사 컷은 반드시 고정 |
| 좌우 회전 | pan left/right | 다른 대상으로 시선을 옮길 때 |
| 상하 회전 | tilt up/down | 키, 크기, 위아래 공개 |
| 다가가기 / 물러나기 | dolly in / dolly out (push in / pull out) | 감정이 쌓임 / 고립감, 상황 공개 |
| 줌 | zoom in/out | 빠르게 하면 충격·깨달음(코믹) |
| 옆으로 이동 | truck left/right | 걷는 캐릭터와 나란히 이동 |
| 따라가기 | tracking / camera follows | 움직이는 캐릭터를 따라감 |
| 돌기 | arc / orbit shot | 감탄, 극적인 순간 |
| 손떨림 | handheld / shaky cam | 놀람, 현장감 |
| 휙 돌리기 | whip pan | 빠른 전환, 장소 이동 |

Veo 가이드는 일부 고급 앵글과 렌즈 표현이 공식적으로 지원되지 않는다고 밝혀요. 그래서 기본 용어를 쓰는 게 안전해요.
