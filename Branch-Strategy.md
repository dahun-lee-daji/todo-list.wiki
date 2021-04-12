# Branch Strategy

<img width="800" alt="스크린샷 2021-04-12 오후 2 49 33" src="https://user-images.githubusercontent.com/68788135/114346545-9f056100-9b9e-11eb-882f-e4bec9fa15c2.png">

- `team-08` 브랜치에서부터 `frontend` 와 `backend` 브랜치를 별도로 생성하여 프로젝트를 진행한다.
- `backend` 브랜치에서 작업 브랜치를 `feature/6/api`와 같이 생성한다.
- 해당 작업을 완료 후 작업 브랜치에서 upstream으로 PR을 보낸다.
- `frontend` 와 `backend` 브랜치에 각각 rebase or merge 하면서 진행한다.
- 최종적으로는 team-08에 frontend와 backend의 브랜치를 모두 merge 한다.
- (+) upstream에서 merge가 되면 team-08에 바로 rebase 하도록 한다.
