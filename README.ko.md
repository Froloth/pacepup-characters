# PacePup Characters

Froloth의 오리지널 캐릭터 네 종류를 소개합니다.

- 복실이 (Boksili): 클로버 스카프를 두른 크림색 강아지
- 레오 (Leo): 별 스카프를 두른 황금빛 아기 동물
- 피포 (Pipo): 노란 망토를 입은 민트색 꼬마 공룡 물개
- 모모 (Momo): 새싹을 단 복숭아색 강아지

카탈로그는 각 팩의 `character.json`과 미리보기를 참조합니다. 데스크톱 프레임은 160 x 160 픽셀, 메뉴 바 프레임은 44 x 36 픽셀입니다. 밝은 배경과 어두운 배경에서의 비교는 `docs/catalog_atlas.png`, v1 규약은 `SPEC.md`에서 확인할 수 있습니다.

## 캐릭터 팩 만들기

1. 배포 권한이 있는 오리지널 그림을 준비합니다. idle, walk A, walk B, run A, run B, sit, dangle, fever, happy 순서로 3 x 3 셀을 채웁니다. 각 포즈를 셀 안에 두고 균일한 파란 배경과 닫힌 어두운 외곽선을 사용합니다.
2. 기본 캐릭터 시트는 PacePup Forge로 처리하거나 동일한 PNG 파일을 직접 만듭니다. 새 ID는 Forge의 캐릭터 목록에 메타데이터를 추가하고 빌드한 뒤 카탈로그에 등록합니다. 규격의 프레임 순서와 개수를 지켜주세요.
3. `schema/character.schema.json`에 맞춰 `character.json`을 작성합니다. 팩 내부 상대 경로를 쓰고 제작자와 라이선스를 명시합니다.
4. Draft 2020-12 검증기로 JSON을 검사하고 Forge 검증 명령을 실행합니다. 아틀라스에서 테두리, 잘림, 발 위치와 애니메이션 품질을 확인합니다.

Forge 디렉터리에서 실행합니다.

```sh
swift run pacepup-forge build-all --raw-dir fixtures/raw_sheets --out-repo ../pacepup-characters
swift run pacepup-forge validate --repo ../pacepup-characters
swift run pacepup-forge atlas --repo ../pacepup-characters --out ../pacepup-characters/docs/catalog_atlas.png
```

오리지널 캐릭터 팩은 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)으로 제공됩니다. Froloth를 표시하고 라이선스를 연결하며 변경 사항을 명시해 주세요. 스키마와 스크립트에는 `LICENSE`의 MIT 라이선스가 적용됩니다.
