_**2020.2.3**_

### serialport 이슈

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