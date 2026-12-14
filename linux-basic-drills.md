**1. Navigate to your home directory**

<details>
<summary>정답 보기</summary>

```bash
cd ~   # ~ : 현재 로그인한 사용자의 홈디렉터리를 의미함.
```
</details>

**2. List the contents of your home directory**

<details>
<summary>정답 보기</summary>

```bash
ls ~ # 현재 작업경로와 무관하게 홈 디렉터리의 목록을 조회
```
</details>

**3. Change to the `/etc` directory**

<details>
<summary>정답 보기</summary>

```bash
cd /etc # /으로 시작하는 절대 경로를 통해 이동
```
</details>

**4. Print your current working directory**

<details>
<summary>정답 보기</summary>

```bash
pwd # print working directory, 현재 위치한 전체 경로 출력
```
</details>

**5. Move back to your home directory using an absolute path**

<details>
<summary>정답 보기</summary>

```bash
cd /home/계정명 # root(/)부터 시작하는 절대 경로로 홈 디렉터리 지정
```
</details>

**6. List all files in your home directory, including hidden files**

<details>
<summary>정답 보기</summary>

```bash
ls -a ~   # -a는 점(.)으로 시작하는 숨김 파일 포함 출력 (-A 사용 시 . 및 .. 제외)
```
</details>

**7. Use the long listing format to display files in `/etc`, sorted by file size**

<details>
<summary>정답 보기</summary>

```bash
ls -lS /etc   # -l(상세 정보) + -S(파일 크기 기준 내림차순, 큰 파일이 위 / 오름차순은 -lSr)
```
</details>

**8. Display the directory structure of `/var/log` using `tree`, limiting the depth to 2 levels**

<details>
<summary>정답 보기</summary>

```bash
tree -L 2 /var/log   # -L n 옵션으로 탐색 깊이 제한 (RHEL 계열은 sudo dnf install tree 필요)
```
</details>

**9. List only the directories in your home directory**

<details>
<summary>정답 보기</summary>

```bash
tree -d ~ # -d 옵션은 일반 파일을 제외하고 디렉터리만 트리 구조로 출력
```
</details>

**10. Use `ls` to display files in `/tmp`, sorted by modification time**

<details>
<summary>정답 보기</summary>

```bash
ls -t /tmp # -t는 수정 시간 기준 내림차순(최신 파일이 위 / 역순은 -tr)
```
</details>