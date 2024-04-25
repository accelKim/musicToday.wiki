# api에서 노래가 없는데 값을 주는 문제
- **문제 상황** : api에서 url로 뮤직플레이어를 받아오는데 mp3가 없어도 id를 기반으로 무조건 url을 생성해서 던져줌
 - **의도했던 기능** : url이 있는지 없는지를 구분하여 없을경우의 예외처리
 - **트러블** : 수많은 오류메세지와 함께 나에게 빨간맛을 선물해 주었다.

- **트러블 원인 추론** <br> Genius Api에 해당 노래에 대한 mp3가 없어도 url을 던져주어 실제로 노래가 없지만 플레이어를 생성 및 재생시키려 하여 생기는 문제라고 생각했다

- **해결 방법**
 - **과정1** : 해당 오류는 api단에서 존재하지 않는 mp3의 url을 주어 내가 해결할 수 없다고 생각하고 넘어가려 했다.
![b6ed5a74bd8c690b456261a72b3befb2](https://github.com/accelKim/musicToday/assets/141791880/06e88bf9-3df0-4d4b-af5f-5ab731d25100)
 - **과정2** : 하지만 나는 이렇게 대단한 api를 만들어낸 Genius사가 이렇게 까지 허술하진 않을거라 생각하고 api에서 주는 데이터를 살펴보던중 apple_music_id라고 
또 다른 id를 던져주고 있는 것을 보았다 그래서 Genius api의 ID와 Apple Music의 ID가 서로 달라생긴는 문제인줄 알았지만 그렇다고 apple_music_id를 넣는다고 정상적으로 작동하지는 않았다 그저  apple_music_id의 값이 null이면 노래가 없다는 뜻이였고  apple_music_id값의 존재유무로 예외처리를 하여 해결하였다.

![스크린샷 2024-04-25 161417](https://github.com/accelKim/musicToday/assets/141791880/3088aaa2-d4c7-4324-b946-75f44c2e4cfa)
