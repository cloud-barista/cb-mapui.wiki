## Prerequisite

 - npm, Node.js
   - https://github.com/nodesource/distributions 의 Node.js **v16.x** 설치 (아래 설치 명령어 예시 참조)
     ```bash
     # Using Ubuntu
     curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
     sudo apt-get install -y nodejs
     ```

 - 의존 node 패키지: `package.json` 참고
    `package.json` 를 기준으로 모든 의존 패키지(ol 및 parcel 포함) 설치
     ```bash
     npm install
     ```
     (Openlayers: https://openlayers.org/en/latest/doc/tutorials/bundle.html )

## Build

 - Build
  ```bash
  npm run build
  ```

 - Run the server

  ```bash
  npm start
  ```

  (출력 예시)
  ```
  Server running at http://localhost:1324
  ✨ Built in 6.32s

  # Access to http://x.x.x.x:1324/ (ex: http://localhost:1324/)
  ```
