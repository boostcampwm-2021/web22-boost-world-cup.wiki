# Git Convention

## branch전략
- git-flow사용
- branch합칠 때 rebase 이용
- master, dev, 개인브랜치 형태로 구성
  - dev브랜치 : 개발시 사용하는 브랜치
  - master : release할 때 사용하는 브랜치
- 하루 1PR 필수
- commit할 때 로그 및 불필요한 주석 제거


## Commit convention
```
# type: subject
##### Subject 50 characters ################# -> |

# Body Message
######## Body 72 characters ####################################### -> |

# Issue Tracker Number or URL

# --- COMMIT END ---
# Type can be
#   config  : changes to config file
#   feat    : new feature
#   fix     : bug fix
#   refactor: refactoring production code
#   docs    : changes to documentation
#   design  : UI creation or modification
#             CSS application or modification
#   setup   : set up or update folders or overall structures
#   chore   : updating grunt tasks etc
#             no production code change
#   style   : formatting, missing semi colons, etc; no code change

# ------------------
# Remember me ~
#   Capitalize the subject line
#     제목줄은 대문자로 시작한다.
#   Use the imperative mood in the subject line
#     제목줄은 명령어로 작성한다.
#   Do not end the subject line with a period
#     제목줄은 마침표로 끝내지 않는다.
#   Separate subject from body with a blank line
#     본문과 제목에는 빈줄을 넣어서 구분한다.
#   Use the body to explain what and why vs. how
#     본문에는 "어떻게" 보다는 "왜"와 "무엇을" 설명한다.
#   Can use multiple lines with "-" for bullet points in body
#     본문에 목록을 나타낼때는 "-"로 시작한다.
# ------------------
```
