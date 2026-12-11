# 04. AI 영상 프롬프트에서 카메라를 적는 법

출처 (2026-12-11 확인)
- Google Veo: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide
- Kling 3.0 Omni: https://kling.ai/quickstart/klingai-video-3-omni-model-user-guide (2026-02 글)
- Alibaba Wan: https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt (2026-10 수정)
  - 이 페이지는 일부만 원문으로 확인했고 나머지는 요약으로 읽었어요. 요약에서 가져온 내용은 [요약]으로 표시했어요.

## 업체별 프롬프트 공식
| 업체 | 권장 구조 |
|---|---|
| Veo | 주체 · 동작 · 장면 · 카메라 앵글 · 카메라 움직임 · 렌즈 · 스타일 · 소리. 모든 요소를 다 쓸 필요는 없음 |
| Wan (기본) | 주체 + 장면 + 움직임 |
| Wan (고급) | 주체 + 장면 + 움직임 + 미적 요소(조명, 화면 크기, 앵글, 렌즈, 카메라 움직임) + 스타일 |
| Wan (이미지→영상) | 움직임 + 카메라 움직임. 카메라를 멈추려면 "fixed camera" |
| Wan (여러 컷) | 전체 설명 + 컷 번호 + 시간 + 컷 내용 (`Shot 1 [0–3 s] ...`) |
| Kling 3.0 | 컷별로 `Shot 1 (3s): Wide shot, ...` 형식, 한 번에 최대 15초 |

## 이 에이전트에 반영한 공통 원칙
1. **한 클립 = 한 연속 컷.** Wan 가이드에 따르면 컷 전환은 클립 사이에서 일어나고 클립 안에서는 일어나지 않아요. 그래서 이 에이전트는 컷마다 프롬프트를 따로 만들어요.
2. **카메라 용어는 표준 영어로** 써요. 예: medium shot, eye-level, static camera, slow dolly in.
3. **빼고 싶은 것은 "no"나 "don't"로 적지 않아요** (Veo 가이드). 보고 싶은 것을 긍정형으로 적어요. 예: "only one character in frame".
4. **동작은 단순하고 짧게** 적어요 (Wan 가이드). 길고 복잡한 연속 동작은 잘 안 돼요.
5. **글자는 정확히 안 나와요** (Wan 가이드). 화면 속 글자는 편집에서 넣어요.
6. **카메라 움직임은 한 컷에 하나** [일반 지식 + 실사용 경험]. 공식 문서에 이런 규칙이 명시되어 있지는 않아요.
7. 돌기(orbit)는 45도 이내가 안전해요 [요약].

## 소리 · 대사
- Veo는 소리를 원하면 별도 문장으로 적으라고 해요. 대사는 `캐릭터 says: "..."` 형식이에요.
- Wan은 목소리를 "대사 + 감정 + 톤 + 속도 + 음색 + 억양"으로 적어요. 소리를 끄려면 "No dialogue." / "No background music."
- **Wan 가이드는 특정 단어에 입모양을 맞춘 대사가 프롬프트만으로는 안정적이지 않다고 밝혀요.** 그래서 대사 컷은 [05 문서](05-dialogue-lipsync.md)의 "목소리 먼저 + 오디오 입력" 방식을 써요.
