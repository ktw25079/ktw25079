# 강태욱 · 충남대학교

**기계공학 포트폴리오**　·　기구설계 / 동역학 해석 / 로봇 제어

RC카를 모델링하고 제작했습니다. 해석에서는 관절 하중을 계산하고, 실물 로봇에서는 주행·파지 오류를 찾아 제어 로직을 보완했습니다.

## 대표 프로젝트

<table>
<tr>
<td width="29%" align="center"><a href="https://github.com/ktw25079/AeroMotionReWing#readme"><img width="210" src="https://raw.githubusercontent.com/ktw25079/AeroMotionReWing/main/cad/isometric.png" alt="RC카 조립 모델"></a></td>
<td><b><a href="https://github.com/ktw25079/AeroMotionReWing#readme">RC카 액티브 리어윙</a></b><br>차량 CAD와 실물 제작, RecurDyn 조인트 설정을 담당했습니다. 윙이 한 바퀴 넘게 돌던 문제를 팀과 함께 해결해 66초 해석에서 윙각이 <b>4.56°~88.92°</b>로 움직였습니다.<br><a href="https://github.com/ktw25079/AeroMotionReWing/blob/main/presentation/Portfolio.pdf">2쪽 요약</a> · <a href="https://github.com/ktw25079/AeroMotionReWing/blob/main/cad/README.md">설계 치수</a> · <a href="https://github.com/ktw25079/AeroMotionReWing/blob/main/prototype/wing-driving.mp4">실물 주행 영상</a></td>
</tr>
<tr>
<td align="center"><a href="https://github.com/ktw25079/Intelligent_Robot_Practice#readme"><img width="210" src="https://raw.githubusercontent.com/ktw25079/Intelligent_Robot_Practice/main/week13_project/screenshots/run1209-a-grasp.jpg" alt="TurtleBot3가 물체를 잡는 모습"></a></td>
<td><b><a href="https://github.com/ktw25079/Intelligent_Robot_Practice#readme">TurtleBot3 자율 운반</a></b><br>ROS 2로 주행과 파지를 연결하고, 도착 오판과 빈손 운반에 재시도 로직을 적용했습니다. 상자 위치를 바꾸며 <b>실물 3회 연속 완주</b>했습니다. 제한 시간은 170초, 완주 기록은 113.32~133.28초입니다.<br><a href="https://github.com/ktw25079/Intelligent_Robot_Practice/blob/main/week13_project/README.md#결과">시연과 실행 기록</a> · <a href="https://github.com/ktw25079/Intelligent_Robot_Practice/blob/main/week13_project/ire_final_project/ire_final_project/mission.py">미션 코드</a></td>
</tr>
<tr>
<td align="center"><a href="https://github.com/ktw25079/System_Dynamics#readme"><img width="210" src="https://raw.githubusercontent.com/ktw25079/System_Dynamics/main/assets/ur3_poses.png" alt="관절각으로 복원한 UR3 조립 자세"></a></td>
<td><b><a href="https://github.com/ktw25079/System_Dynamics#readme">UR3 조립 경로와 관절 토크</a></b><br>조립 자세 20개를 설계하고 관절 회전축과 출력 좌표계를 대조했습니다. 18.5초 해석에서 부하가 가장 큰 어깨 관절의 토크는 <b>최대 54.079 N·m</b>, 실효값 28.300 N·m였습니다.<br><a href="https://github.com/ktw25079/System_Dynamics/blob/main/docs/Portfolio.pdf">2쪽 요약</a> · <a href="https://github.com/ktw25079/System_Dynamics/blob/main/docs/torque_review.md">토크 계산 근거</a></td>
</tr>
</table>

## 공학 계산과 프로그래밍

- [MATLAB 수치해석](https://github.com/ktw25079/Engineering_Computer_Applications#readme) · 3링크 로봇팔 궤적과 외팔보 처짐 등 공학 문제 37개를 풀고 해석해와 기하 조건으로 검증했습니다.
- [C 프로그래밍](https://github.com/ktw25079/Programming_Language#readme) · C11 프로그램 50개를 작성하고 GCC·Zig·MSVC에서 각각 178개 검사를 통과했습니다.
