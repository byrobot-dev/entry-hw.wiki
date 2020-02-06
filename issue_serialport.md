
## _**2020.2.3**_ - serialport 이슈

아래 이슈 이후 엔트리 하드웨어를 1.9.2에서 1.9.3으로 업데이트한 브랜치를 머지한 이후에 빌드가 또 안됨.

yarn, yarn start, npm install, npm run start 등등 아무리 실행해도 실행이 안되는 상태

결국 node_modules 폴더를 통째로 다 지우고 아래의 명령을 차례로 실행함

> yarn
>
> yarn start

위의 명령을 실행하니 오류가 발생하면서 실행 안됨

까먹은게 있는 것 같아서 아래의 명령을 차례로 실행

> npm rebuild
>
> npm run start

안됨. 다시 아래의 명령 실행

> npx electron-rebuild -f
>
> yarn
>
> yarn start

이제 정상 작동. 앞으로 처음 Merge를 한 이후에는 작업 진행 중에 절대로 Merge를 하지 말아야겠다고 생각하게 되었다.

이럴거면 정상적인 빌드 순서의 배치 파일을 만들고 rusFirst.bat 같은 이름으로 넣어주면 좋을텐데.

매번 새로 프로젝트를 시작할 때 애먹이더니 이번엔 중간에 Merge를 하는 바람에 또 새로 시작하는 기분이었다.

앞으로 남은 작업 기간동안 절대로 Merge는 하지 않으리라

아래는 실제 명령을 실행한 것
> npm
>
> npx electron-rebuild
>
> npx electron-rebuild -f
>
> yarn
>
> yarn start
>
> npx electron-rebuild -f
>
> yarn
>
> npm rebuild
>
> npm run start
>
>  npx electron-rebuild -f
>
> yarn
>
> yarn start

<br>
<br>

## _**2020.2.3**_ - serialport 이슈

> C:\Program Files\nodejs>npm --version
>
> 6.13.6
> 
> C:\Program Files\nodejs>node --version
>
> v13.7.0
> 
> C:\Program Files\nodejs>python --version
>
> Python 2.7.17

**entry-hw**를 **npm install**로 빌드하면 빌드는 정상적으로 되는 것처럼 보이나
**npm run start**로 실행했을 때 serialport 오류가 항상 발생했음

이 때 **yarn**으로 빌드 후 **yarn start**를 하니 정상적으로 동작.

이런류의 오류를 매 번 엔트리 하드웨어를 추가할 때마다 만나게 되나
여기에 맞는 대답이 없어서 해결이 안되고 있던 차에 이것저것 시도하다보니 해결이 되었음.

다행히 현재 작업에서 **Visual Studio 2019**와의 충돌은 없는 것으로 보임

현재 모든 명령 실행은 **Visual Studio Code**의 **Terminal**에서 하고 있음