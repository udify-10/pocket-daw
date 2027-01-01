# Pocket DAW
개인용 브라우저 레코더. index.html을 내려받아 열거나 localhost에서 실행한다. 마이크 권한이 필요하다. 헤드폰 사용을 권장한다.

GitHub 파일 미리보기에서는 실행되지 않는다. index.html을 다운로드해 브라우저로 열고 마이크가 차단되면 HTTPS 또는 localhost에서 실행한다.

1. **MP3 · 오디오 추가**로 재생 위치에 가져오거나 파일을 원하는 트랙과 마디에 놓는다. 겹치는 오디오는 다음 빈 트랙에 들어간다. BPM 변경 시 드럼은 템포를 따르고 오디오의 시작 박자는 유지된다. 오디오 자체의 속도는 바뀌지 않는다.
2. 드럼 샘플을 선택하고 빈 칸을 클릭한다. 패턴 A~D를 편집하고 원하는 구간에 배치한다. 같은 패턴을 쓰는 클립은 함께 변경된다. Esc로 선택을 해제한다.
3. 클립을 끌어 이동하고 오른쪽 끝으로 길이를 조절한다. Shift를 누르고 끌면 복제된다. Alt로 스냅을 해제한다. 눈금에서 위치를 정한 뒤 S로 분할하고 D로 이어서 복제한다. Ctrl 또는 Cmd + Z로 되돌린다.
4. 트랙마다 볼륨과 좌우 팬, M 음소거, S 솔로를 조절한다. 반복 범위는 시작 마디와 길이로 지정한다. 메트로놈은 WAV에 포함되지 않는다.
5. 녹음은 재생선부터 시작하며 반복은 녹음 중 꺼진다. 단일 보컬 클립을 선택하고 키와 스케일, 강도를 지정해 음정을 보정한다. 원본 복원이 가능하다. 잡음이나 화음에서는 왜곡될 수 있다.
6. 닫기 전에 프로젝트를 .pocket으로 저장한다. 원본 오디오까지 포함하므로 파일이 커질 수 있다. WAV는 전체 편곡을 스테레오 44.1 kHz 16비트로 출력한다. 파일은 브라우저에서 처리한다.

MP3 fallback — [js-mp3](https://github.com/soundbus-technologies/js-mp3), MIT. License included in index.html.

Drum one-shots — Signature Sounds, CC0, via [web-audio-fx](https://github.com/usein-abilev/web-audio-fx/blob/main/CREDITS.md). Kick, Snare, Clap, Hi-Hat (01).