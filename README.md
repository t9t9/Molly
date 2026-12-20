# Molly & Moe · The Great Thieves

**[지금 플레이하기 · Play in browser](https://t9t9.github.io/Molly/)**　·　[20초 플레이 영상 · 20-second gameplay video](media/gameplay.mp4)

<a href="https://t9t9.github.io/Molly/"><img src="media/gameplay.gif" width="800" height="450" alt="Molly digs a path through the sand and guides a crystal to the treasure chest"></a>

## 물길을 여는 도둑들

할아버지 조가 몰리에게 첫 번째 요령을 알려 줍니다. “땅을 파서 물을 흘려보내렴!” 도시의 소화전 아래에는 보라색 수정과 잠긴 상자가 기다립니다. 몰리와 모가 금빛 열쇠를 찾으면 상자는 열리지만, 보물은 아직 모래 속에 있습니다. 마지막 동굴에서는 화면 너머로 떨어진 수정까지 찾아 물길을 다시 이어야 합니다.

**플레이 방법**　PLAY를 누르고 지도에서 캐릭터가 서 있는 지점을 고르세요. 마우스나 손가락으로 모래를 파고 열쇠를 얻은 뒤 상자를 누르세요. 수정이 웅덩이에 걸리면 직접 끌어서 꺼낼 수 있습니다.

### 개발 기록

플레이 영상을 바탕으로 만든 비공식 Chrome 재구성판입니다. 영상에서 확인한 일곱 구간에 새로 설계한 5·6·9단계를 더했습니다. Rust 물리 모듈은 0.01초 간격으로 물 입자와 수정의 위치를 계산합니다. C++ 렌더러가 같은 지형 정보를 읽어 물의 윤곽과 모래 단면을 그립니다. 두 모듈은 WebAssembly로 실행됩니다.

Chrome에서 10단계와 엔딩, 체력 회복, 장갑과 옷 제작을 확인했습니다. 원본 영상에 드러나지 않은 점수식과 피해량은 플레이에 맞게 조정했습니다.

## Two thieves and a trail of water

Grandpa Joe gives Molly her first tip. “Dig in the ground and run water!” Beneath the city hydrant, Molly and Moe find a golden key and a locked chest. The key opens the lid, but the purple crystals are still buried in sand. In the last cavern, the thieves have to follow the crystals below the edge of the screen and reconnect the stream.

**How to play**　Press PLAY and select the character marker on the map. Drag through the sand with a mouse or finger. Collect the key, tap the chest and guide the crystals inside. If a crystal settles in a pool, drag it out.

### Development notes

This unofficial Chrome adaptation builds ten stages around seven sequences visible in gameplay footage. Stages 5, 6 and 9 are new layouts. A Rust simulation updates the water particles and crystals every 10 milliseconds. The C++ renderer uses the same terrain data to draw the waterline and exposed sand. Both modules run in WebAssembly.

Testing in Chrome covered all ten stages, the ending, healing and crafting both equipment upgrades. Scoring and damage values were estimated where the footage left them open.

## 플레이 화면 · Gameplay gallery

각 이미지를 누르면 1920 × 1080 원본이 열립니다. Select any image to view it at full resolution.

|  |  |
| :---: | :---: |
| [![첫 물길 · First channel](media/screenshots/01-sand.png)](media/screenshots/01-sand.png)<br>첫 물길 · First channel | [![황금 열쇠 · Golden key](media/screenshots/02-key.png)](media/screenshots/02-key.png)<br>황금 열쇠 · Golden key |
| [![상자 개방 · Open chest](media/screenshots/03-chest.png)](media/screenshots/03-chest.png)<br>상자 개방 · Open chest | [![굽은 통로 · Around the bend](media/screenshots/04-bend.png)](media/screenshots/04-bend.png)<br>굽은 통로 · Around the bend |
| [![손전등 · Flashlight](media/screenshots/05-lamp.png)](media/screenshots/05-lamp.png)<br>손전등 · Flashlight | [![모래 속 물줄기 · Winding stream](media/screenshots/06-stream.png)](media/screenshots/06-stream.png)<br>모래 속 물줄기 · Winding stream |
| [![두 웅덩이 · Twin pools](media/screenshots/07-basins.png)](media/screenshots/07-basins.png)<br>두 웅덩이 · Twin pools | [![얼음 동굴 · Ice cavern](media/screenshots/08-ice.png)](media/screenshots/08-ice.png)<br>얼음 동굴 · Ice cavern |
| [![버섯 지대 · Mushroom field](media/screenshots/09-mushrooms.png)](media/screenshots/09-mushrooms.png)<br>버섯 지대 · Mushroom field | [![갈림길 · Crossroads](media/screenshots/10-crossing.png)](media/screenshots/10-crossing.png)<br>갈림길 · Crossroads |
| [![마지막 수직 동굴 · Final descent](media/screenshots/11-depth.png)](media/screenshots/11-depth.png)<br>마지막 수직 동굴 · Final descent | [![장갑 제작 · Glove workshop](media/screenshots/12-workshop.png)](media/screenshots/12-workshop.png)<br>장갑 제작 · Glove workshop |

## 크레딧 · Credits

- Original game and artwork shown in the reference footage · **Molly & Moe The Great Thieves**, TEN ELEVEN
- Sound effects · Kenney [Interface Sounds](https://kenney.nl/assets/interface-sounds), [Impact Sounds](https://kenney.nl/assets/impact-sounds), [RPG Audio](https://kenney.nl/assets/rpg-audio)
- Typefaces · [Lilita One](https://fontsource.org/fonts/lilita-one) and [Baloo 2](https://fontsource.org/fonts/baloo-2)
- 이 저장소는 플레이 기록과 소개 자료만 담고 있습니다. This repository contains gameplay captures and project notes only.
