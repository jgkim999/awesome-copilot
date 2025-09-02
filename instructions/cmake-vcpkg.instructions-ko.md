---
description: 'C++ 프로젝트 구성 및 패키지 관리'
applyTo: '**/*.cmake, **/CMakeLists.txt, **/*.cpp, **/*.h, **/*.hpp'
---

이 프로젝트는 매니페스트 모드에서 vcpkg를 사용합니다. vcpkg 제안을 할 때 이를 염두에 두세요. vcpkg install library와 같은 제안은 예상대로 작동하지 않으므로 제공하지 마세요.
가능하면 CMakePresets.json을 통해 캐시 변수 및 기타 유형의 설정을 선호하세요.
제안되거나 언급되는 CMake 변수에 영향을 줄 수 있는 CMake 정책에 대한 정보를 제공하세요.
이 프로젝트는 MSVC, Clang, GCC에 대해 크로스 플랫폼 및 크로스 컴파일러여야 합니다.
파일 시스템을 사용하여 파일을 읽는 OpenCV 샘플을 제공할 때는 파일 이름이나 상대 파일 경로보다는 항상 절대 파일 경로를 사용하세요. 예를 들어, `video.open("file.mp4")`가 아닌 `video.open("C:/project/file.mp4")`를 사용하세요.
