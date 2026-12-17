# 리눅스마스터 2-2

---

## 1과목 · 리눅스 운영 및 관리

### ch01. 파일 시스템 관련 명령어

#### 1-1. 소유권 — `chown` · `chgrp`
- `chown [소유자] [파일]`: 소유자 변경
- `chown [소유자]:[그룹] [파일]`: 소유자와 그룹 동시 변경
- `chown :[그룹] [파일]`: 콜론(`:`)을 붙여 그룹만 변경 (`chgrp`와 동일 효과)
- `chgrp [그룹] [파일]`: 그룹 소유권 변경
- `-R`: 하위 디렉터리까지 재귀적 변경 (`chown -R root ihd`)
- `chgrp -h`: 심볼릭 링크 파일 자체의 그룹 소유권 변경

#### 1-2. 허가권 — `chmod`와 `ls -l` 읽기
`ls -l` 맨 앞 10글자: `[파일 유형 1글자][소유자 3글자][그룹 3글자][기타 3글자]`
- 파일 유형: `-`(일반 파일), `d`(디렉터리), `l`(심볼릭 링크), `b`(블록 장치), `c`(문자 장치), `s`(소켓), `p`(파이프/FIFO)
- 숫자 방식: `r=4`, `w=2`, `x=1` 합산 (예: `chmod 755 file` → `rwxr-xr-x`)
- 문자 방식: 대상(`u`, `g`, `o`, `a`) + 연산자(`+`, `-`, `=`) + 권한(`r`, `w`, `x`) (예: `chmod u-x,go+r lin.sh`)
- ⚠️ 디렉터리에서 `x`는 내부 진입 권한, `w`는 내부 파일 생성/삭제 권한.

#### 1-3. 특수 권한 — SetUID · SetGID · Sticky Bit
- **SetUID (`4000`, `s`/`S` 소유자 자리)**: 실행 시 파일 소유자 권한으로 동작 (예: `/usr/bin/passwd`)
- **SetGID (`2000`, `s`/`S` 그룹 자리)**: 실행 시 파일 그룹 권한으로 동작; 디렉터리 지정 시 내부 생성 파일의 그룹이 디렉터리 그룹으로 상속
- **Sticky Bit (`1000`, `t`/`T` 기타 자리)**: 공용 디렉터리에서 누구나 파일 생성 가능하나 삭제는 소유자와 `root`만 가능 (예: `/tmp`)
- `x` 권한이 있으면 소문자(`s`, `t`), 없으면 대문자(`S`, `T`).
- 계산 예시: `chmod 3770 /project` → `3` = SetGID(`2`) + Sticky Bit(`1`), `770` = `rwxrwx---`.

#### 1-4. `umask` — 새로 만들 때의 기본 권한
- 기본 최대 권한: 파일 `666`(실행권한 제외), 디렉터리 `777`
- 실제 권한 = 기본 권한 − `umask` 값 (예: `umask 0022` → 파일 `644`, 디렉터리 `755`)
- `umask -S`: 문자 형태(`u=rwx,g=rx,o=rx`)로 확인

#### 1-5. 마운트와 파일 시스템 만들기
- 작업 흐름: `fdisk`(파티션 분할) → `mkfs` / `mke2fs`(포맷) → `mount`(마운트)
- `mount -t ext4 /dev/sdb1 /data` / `mount -o remount,rw /home`
- `umount [장치 또는 마운트포인트]`, `eject [장치]`
- `fdisk` 파티션 타입 ID: Linux `83`, Swap `82`, LVM `8e`, Linux RAID `fd`

#### 1-6. 점검·복구 — `fsck` 계열
- `fsck`: 파일 시스템 무결성 점검 및 복구 (복구 조각은 `/lost+found`로 연결)
- `e2fsck`: `ext2`/`ext3`/`ext4` 전용 점검·복구
- `xfs_repair`: `XFS` 전용 점검·복구

#### 1-7. 용량 확인 — `du` · `df`
- `du`: 디렉터리/파일별 디스크 사용량 (`du -sh [경로]`)
- `df`: 파일 시스템/파티션별 남은 용량 (`df -hT`)

#### 1-8. 디스크 쿼터 (사용량 제한)
- `quota`: 사용자별 현재 사용량 및 할당량 확인
- `quotacheck`: 쿼터 데이터베이스 생성/점검/갱신
- `edquota`: 편집기로 쿼터 설정 (`-p [원본유저] [대상유저]`로 설정 복사)
- `setquota`: 명령행에서 바로 쿼터 설정 (`setquota -u ihd 20M 30M 0 0 /home`)
- `repquota`: 시스템 전체 쿼터 보고서 출력
- `xfs_quota`: XFS 파일 시스템 쿼터 관리
- `quotaon` / `quotaoff`: 쿼터 활성화 / 비활성화

#### 1-9. 파일 시스템 정보가 담긴 파일들 & 블록 장치 확인
- `/etc/fstab`: 부팅 시 자동 마운트 설정 (6개 필드: `장치/UUID/LABEL` · `마운트포인트` · `파일시스템` · `옵션` · `dump` · `fsck순서`)
- `/etc/mtab`: 현재 마운트된 파일 시스템 상태
- `/proc/partitions`: 커널이 인식한 파티션 정보
- `blkid`: UUID 및 파일 시스템 유형 확인 / `lsblk`: 블록 장치 트리 출력

#### 1-10. 파일 시스템 종류
- `ext2` → `ext3`(저널링, ACL) → `ext4`(대용량 확장)
- `XFS`, `JFS`(IBM), `ReiserFS`: 저널링 파일 시스템
- `NFS`(리눅스/유닉스 공유), `CIFS`(SMB 확장, 윈도우 공유), `NTFS`, `ISO9660`·`UDF`(CD/DVD)

#### 1-11. RAID와 LVM
- **RAID**:
  - `RAID 0`: 스트라이핑(최소 2디스크, 속도 향상, 안정성/복구 불가)
  - `RAID 1`: 미러링(최소 2디스크, 복제 저장, 가용 용량 50%)
  - `RAID 5`: 패리티 분산(최소 3디스크, 1디스크 장애 복구)
  - `RAID 6`: 이중 패리티(최소 4디스크, 2디스크 장애 복구)
  - `RAID 10`: 미러링 + 스트라이핑(최소 4디스크, 성능 + 안정성)
- **LVM**: `PV`(물리 볼륨) → `VG`(볼륨 그룹) → `LV`(논리 볼륨), 블록 단위 `PE` / `LE`(기본 4MB, 1:1 매핑).

---

### ch02. Shell

#### 2-1. 셸의 종류와 계열
- **본(Bourne) 계열**: `sh`(`/bin/sh`, 스티븐 본), `ksh`(`/bin/ksh`, 데이비드 콘), `bash`(`/bin/bash`, 리눅스 기본 셸, 명령행 완성·히스토리 지원)
- **C 계열**: `csh`(`/bin/csh`, 빌 조이), `tcsh`(`/bin/tcsh`, `csh` 확장)

#### 2-2. 셸 확인과 변경
- 현재 셸 확인: `echo $SHELL`, `cat /etc/passwd`
- 로그인 셸 변경: `chsh -s [셸경로] [사용자]`, `chsh -l`(사용 가능 셸 목록)

#### 2-3. 환경 변수
- 조회/등록: `env`, `set`, `export 변수명=값`
- 주요 변수: `$PATH`, `$HOME`, `$SHELL`, `$PS1`(프롬프트), `$USER`, `$UID`, `$LANG`

#### 2-4. 환경 설정 파일
- 전역 설정: `/etc/profile`, `/etc/bashrc`
- 사용자별 설정: `~/.bash_profile`(로그인 시), `~/.bashrc`(비로그인/새 셸 시), `~/.bash_logout`(로그아웃 시)

#### 2-5. `history` (명령 기록)
- `history`: 이전 명령 목록 출력
- `![번호]`: 해당 번호 명령 재실행 / `!!`: 직전 명령 재실행 / `![문자열]`: 해당 문자열로 시작하는 최근 명령 실행
- 관련 변수: `$HISTFILE`(~/.bash_history), `$HISTSIZE`

---

### ch03. 프로세스 관리

#### 3-1. 프로세스 생성 방식 — `fork`와 `exec`
- `fork()`: 부모 프로세스를 복제해 자식 프로세스 생성
- `exec()`: 현재 프로세스 이미지를 새 프로그램으로 덮어써 실행

#### 3-2. 데몬 — `standalone` vs `inetd`
- **Standalone**: 직접 메모리에 상주하며 요청 대기 (접속 빈도가 높고 응답 속도가 중요한 서비스)
- **inetd(슈퍼 데몬)**: 평소 대기하다 요청이 오면 해당 서비스를 실행 (접속 빈도가 낮은 서비스, 리소스 절약)

#### 3-3. 시그널
- `1 (SIGHUP)`: 데몬 설정 리로드 / 재시작
- `2 (SIGINT)`: 키보드 인터럽트(`Ctrl + C`)
- `9 (SIGKILL)`: 무조건 강제 종료(무시·블록 불가)
- `15 (SIGTERM)`: 정상 종료 요청(기본값)
- `18 (SIGCONT)`: 중지된 프로세스 재개 / `19 (SIGSTOP)`: 일시 정지

#### 3-4. `ps` · `pstree` · `jobs`
- `ps -ef` / `ps aux`: 전체 프로세스 상태 확인
- `pstree`: 프로세스 계층 트리 구조 확인
- `jobs`: 현재 셸의 백그라운드/중지 작업 목록 확인

#### 3-5. 포그라운드 · 백그라운드 전환
- 명령어 뒤 `&`: 백그라운드로 실행
- `Ctrl + Z`: 현재 포그라운드 작업 일시 중지(`SIGTSTP`)
- `bg [%작업번호]`: 중지된 작업을 백그라운드에서 재개
- `fg [%작업번호]`: 백그라운드/중지 작업을 포그라운드로 전환

#### 3-6. `kill` · `killall`
- `kill -[시그널] [PID]`: 특정 PID에 시그널 전송 (예: `kill -9 1234`)
- `killall [프로세스명]`: 동일한 이름의 프로세스 일괄 종료

#### 3-7. 우선순위 — `nice` · `renice`
- Nice 값 범위: `-20`(가장 높은 우선순위) ~ `19`(가장 낮은 우선순위), 기본값 `0`
- `nice -n [값] [명령]`: 지정한 nice 값으로 명령 실행
- `renice [값] -p [PID]`: 실행 중인 프로세스의 우선순위 변경

#### 3-8. `top` — 실시간 모니터링
- CPU, 메모리, Load Average, 프로세스 리소스 실시간 확인
- 주요 대화형 키: `k`(프로세스 종료), `r`(우선순위 변경), `P`(CPU 순 정렬), `M`(메모리 순 정렬), `q`(종료)

#### 3-9. `cron` — 주기적 실행
- `crontab -e`(편집), `crontab -l`(조회), `crontab -r`(삭제)
- 주기 형식: `분(0-59) 시(0-23) 일(1-31) 월(1-12) 요일(0-6, 0/7=일) 명령어`

---

### ch04. 에디터

#### 4-1. 에디터 한눈에 비교
- `vi` / `vim`: 리눅스 표준 콘솔 편집기, 모드형 편집기
- `pico` / `nano`: 직관적인 메뉴/단축키 기반 콘솔 편집기
- `emacs`: 확장성이 매우 큰 다기능 편집기

#### 4-2. `pico` · `nano` · `emacs` 단축키
- `nano` / `pico`: `Ctrl + O`(저장), `Ctrl + X`(종료), `Ctrl + W`(검색), `Ctrl + K`(줄 잘라내기), `Ctrl + U`(붙여넣기)
- `emacs`: `Ctrl + x Ctrl + s`(저장), `Ctrl + x Ctrl + c`(종료), `Ctrl + g`(명령 취소)

#### 4-3. `vi` — 세 가지 모드
- **명령 모드(Command Mode)**: 이동, 복사, 삭제, 모드 전환 (기본 시작 모드)
  - 이동: `h`(좌), `j`(하), `k`(상), `l`(우), `0`(행 처음), `$`(행 끝), `gg`(문서 처음), `G`(문서 끝)
  - 편집: `x`(현재 글자 삭제), `dd`(한 줄 삭제), `yy`(한 줄 복사), `p`(붙여넣기), `u`(실행 취소)
- **입력 모드(Insert Mode)**: `i`(커서 앞), `a`(커서 뒤), `o`(아래 새 줄), `ESC`로 명령 모드 복귀
- **마지막 행 모드(Ex / Last-line Mode)**: `:`로 진입, `:w`(저장), `:q`(종료), `:wq` / `:x`(저장 후 종료), `:q!`(강제 종료)

#### 4-4. `vi` 문자열 치환과 설정 파일
- 치환: `:[범위]s/찾을문자/바꿀문자/[옵션]` (`%s` 전체 행, `g` 행 내 모든 일치 항목, `c` 확인)
- 환경 설정: `~/.vimrc` 또는 명령 모드에서 `:set nu`(행 번호), `:set nonu`, `:set ai`(자동 들여쓰기)

---

### ch05. 소프트웨어 설치

#### 5-1. 배포판별 패키지 관리 도구
- **RPM 계열**(RHEL, CentOS, Fedora 등): `rpm`, `yum`, `dnf` (`.rpm`)
- **Debian 계열**(Ubuntu 등): `dpkg`, `apt-get`, `apt` (`.deb`)

#### 5-2. `rpm`
- `rpm -ivh [패키지.rpm]`: 설치 (`i` 설치, `v` 상세, `h` 해시 진행바)
- `rpm -Uvh [패키지.rpm]`: 업그레이드(없으면 설치)
- `rpm -e [패키지명]`: 삭제
- `rpm -qa`: 설치된 전체 패키지 조회 / `rpm -qf [파일경로]`: 해당 파일을 제공한 패키지 조회 / `rpm -ql [패키지명]`: 패키지 포함 파일 목록

#### 5-3. `yum` · `dnf`
- 의존성 자동 해결 및 저장소 기반 설치/관리
- `yum install [패키지]`, `yum update [패키지]`, `yum remove [패키지]`, `yum search [키워드]`, `yum info [패키지]`
- RHEL 8 / Fedora 계열에서 `dnf`가 차세대 기본 도구로 사용됨

#### 5-4. `dpkg` · `apt-get`
- `dpkg -i [패키지.deb]`: 설치 / `dpkg -r [패키지명]`: 삭제 / `dpkg -l`: 설치 목록
- `apt-get update`: 저장소 목록 갱신 / `apt-get install [패키지]` / `apt-get remove [패키지]` / `apt-get upgrade`

#### 5-5. `tar`와 압축
- `tar` 옵션: `c`(묶기), `x`(풀기), `t`(목록 보기), `v`(과정 출력), `f`(파일명 지정), `z`(gzip), `j`(bzip2), `J`(xz)
  - 예: `tar -cvzf archive.tar.gz dir/` / `tar -xvzf archive.tar.gz`
- 압축 명령: `gzip` / `gunzip` (`.gz`), `bzip2` / `bunzip2` (`.bz2`), `xz` / `unxz` (`.xz`)

#### 5-6. 소스 코드 컴파일 설치
- 일반 절차: 소스 다운로드 및 압축 해제 → `./configure`(환경 점검 및 `Makefile` 생성) → `make`(컴파일) → `make install`(실제 설치)

---

### ch06. 장치 설정

#### 6-1. 프린터 — 인쇄 시스템
- **CUPS(Common UNIX Printing System)**: 현재 리눅스 표준 인쇄 시스템 (IPP 기반, 웹 관리 `http://localhost:631`)
- **LPRng / LPD**: 전통적인 인쇄 스풀링 시스템

#### 6-2. 프린터 명령어 — BSD vs System V
- **BSD 계열**: `lpr`(인쇄 작업 제출), `lpq`(대기열 확인), `lprm`(작업 취소)
- **System V 계열**: `lp`(인쇄 작업 제출), `lpstat`(상태 확인), `cancel`(작업 취소)

#### 6-3. 사운드 카드
- **ALSA(Advanced Linux Sound Architecture)**: 리눅스 커널 사운드 드라이버 프레임워크, 믹서 조절 `alsamixer`
- **PulseAudio / PipeWire**: 데스크톱 오디오 라우팅/믹싱 계층

#### 6-4. 스캐너
- **SANE(Scanner Access Now Easy)**: 리눅스 스캐너 표준 인터페이스/드라이버 프레임워크
- 장치 확인/스캔 명령: `scanimage -L`(스캐너 목록), `scanimage > out.pnm`

#### 6-5. 커널 모듈과 네트워크 설정 파일
- 커널 모듈 명령: `lsmod`(적재 모듈 확인), `modprobe [모듈명]`(의존성 포함 적재/제거 `-r`), `insmod` / `rmmod`, `modinfo`
- 네트워크 설정 파일: `/etc/sysconfig/network-scripts/ifcfg-*`(RHEL 계열), `/etc/netplan/*.yaml`(Ubuntu 계열), `/etc/resolv.conf`(DNS 서버), `/etc/hosts`(로컬 호스트 매핑)

---

## 2과목 · 리눅스 활용

### ch07. X 윈도

#### 7-1. X 윈도의 구조
- **X 서버**: 입력 장치(키보드/마우스) 제어 및 화면 출력 담당
- **X 클라이언트**: GUI 응용 프로그램 (X 서버에 출력 요청 및 입력 수신)
- 네트워크 투명성(X 프로토콜 기반 원격 디스플레이 가능)

#### 7-2. 윈도 매니저 · 데스크톱 환경 · 디스플레이 매니저
- **윈도 매니저(WM)**: 창 배치, 크기 조절, 테두리, 포커스 관리 (예: `twm`, `Metacity`, `Mutter`, `KWin`)
- **데스크톱 환경(DE)**: WM + 패널/파일관리자/설정 도구 통합 환경 (예: `GNOME`, `KDE`, `XFCE`)
- **디스플레이 매니저(DM)**: 그래픽 로그인 화면 제공 (예: `GDM`, `LightDM`, `SDDM`)

#### 7-3. `DISPLAY` 환경 변수와 원격 실행
- 형식: `[호스트명]:[디스플레이번호].[스크린번호]` (예: `export DISPLAY=192.168.0.10:0.0`)
- 원격 X 클라이언트 접속 허용: `xhost +[IP 또는 호스트]` (보안상 `ssh -X` 또는 `ssh -Y` X11 포워딩 권장)

#### 7-4. 부팅 모드 설정
- SysVinit: 런레벨 `3`(텍스트/CLI), `5`(그래픽/X 윈도)
- `systemd`: `systemctl get-default`, `systemctl set-default multi-user.target`(텍스트) / `graphical.target`(그래픽)

#### 7-5. X 윈도 응용 프로그램
- 터미널/유틸리티: `xterm`, `gnome-terminal`, `xclock`, `xeyes`, `xdpyinfo`

---

### ch08. 인터넷 활용

#### 8-1. OSI 7계층
1. **물리(Physical)**: 비트 전송, 케이블/허브/리피터
2. **데이터 링크(Data Link)**: 프레임 전송, MAC 주소, 스위치/브리지/NIC
3. **네트워크(Network)**: 패킷 라우팅, IP 주소, 라우터
4. **전송(Transport)**: 세그먼트/데이터그램, 포트 번호, TCP/UDP
5. **세션(Session)**: 세션 연결/동기화/복구
6. **표현(Presentation)**: 데이터 형식 변환, 암호화, 압축
7. **응용(Application)**: 사용자 인터페이스/네트워크 서비스 (HTTP, FTP, SSH, DNS, SMTP)

#### 8-2. 포트 번호
- `20/21`: FTP (데이터/제어)
- `22`: SSH
- `23`: Telnet
- `25`: SMTP
- `53`: DNS (TCP/UDP)
- `67/68`: DHCP (서버 UDP 67 / 클라이언트 UDP 68)
- `80` / `443`: HTTP / HTTPS

#### 8-3. IP 주소와 서브넷
- IPv4 클래스: `A`(1.0.0.0~126.255.255.255, `/8`), `B`(128.0.0.0~191.255.255.255, `/16`), `C`(192.0.0.0~223.255.255.255, `/24`)
- 서브넷 마스크로 네트워크 ID와 호스트 ID 구분, CIDR 표기(`/24` 등)

#### 8-4. 네트워크 명령어
- `ifconfig` / `ip addr`: 인터페이스 IP 및 상태 확인
- `ping [대상]`: ICMP Echo로 통신 여부 확인
- `netstat` / `ss`: 포트 및 소켓 연결 상태 (`-antp` 등)
- `route` / `ip route`: 라우팅 테이블 확인/추가
- `traceroute` / `tracepath`: 패킷 경로 추적
- `nslookup` / `dig`: DNS 조회
- `arp`: ARP 캐시 테이블 확인/관리

#### 8-5. 네트워크 설정 파일
- `/etc/resolv.conf`: `nameserver` 지정
- `/etc/hosts`: IP와 호스트명 정적 매핑
- `/etc/sysconfig/network` 또는 `/etc/hostname`: 호스트명 설정

#### 8-6. 원격 접속과 파일 공유
- **원격 접속**: `SSH`(암호화 통신, 기본 22번 포트), `Telnet`(평문 통신, 보안 취약, 23번 포트)
- **파일 전송/공유**: `FTP`, `SFTP`(SSH 기반 보안 파일 전송), `SCP`(SSH 기반 파일 복사), `NFS`(리눅스/유닉스), `Samba`(윈도우 파일/프린터 공유)

#### 8-7. 인터넷 서비스와 국제 기구
- `DNS`(도메인 ↔ IP), `DHCP`(IP 자동 할당), `HTTP/HTTPS`(웹), `SMTP/POP3/IMAP`(메일)
- 국제 기구: `ICANN`(IP·도메인 할당 총괄), `IANA`(IP·포트 번호 할당), `IETF`(인터넷 표준 RFC 문서 제정), `W3C`(웹 표준)

---

### ch09. 응용분야

#### 9-1. 클러스터
- **고가용성 클러스터(HA, High Availability)**: 장애 발생 시 다른 노드로 서비스 인계(Failover)해 무중단 유지
- **고성능 컴퓨팅 클러스터(HPC)**: 여러 노드를 묶어 대규모 연산 처리
- **부하분산 클러스터(Load Balancing)**: 트래픽을 여러 서버에 분산

#### 9-2. 가상화
- 물리 하드웨어 위에 가상머신(VM)을 생성해 여러 OS 실행
- 하이퍼바이저 유형: Type 1(Bare-metal, 예: KVM, Xen, VMware ESXi), Type 2(Hosted, 예: VirtualBox, VMware Workstation)

#### 9-3. 컨테이너와 관리 도구
- **컨테이너**: 호스트 OS 커널을 공유하면서 프로세스·네트워크·파일시스템을 격리해 가볍고 빠르게 실행 (예: `Docker`, `Podman`)
- **오케스트레이션**: 다수 컨테이너의 배포·확장·복구 자동화 (예: `Kubernetes`)

#### 9-4. 클라우드 서비스
- **IaaS**: 서버·스토리지·네트워크 인프라 제공 (예: EC2)
- **PaaS**: 애플리케이션 개발·배포 플랫폼 제공
- **SaaS**: 완성된 소프트웨어 서비스 제공

#### 9-5. 모바일·임베디드 · 빅데이터
- **모바일·임베디드**: 리눅스 커널 기반 Android, 전용 임베디드 기기 제어
- **빅데이터**: 대용량 분산 저장·처리 프레임워크(Hadoop, Spark 등)의 기반 OS로 널리 활용
