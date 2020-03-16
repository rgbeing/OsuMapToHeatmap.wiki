# Linear Slider

Linear Slider는 모양이 선형인 슬라이더이며, osu 파일에 'L'로 나타납니다.

![Imgur](https://i.imgur.com/auXMOOT.png)  
e.g.) Ocelot - TSUBAKI (Hollow Wings) \[EX EX\]

## Basic concept

선형 슬라이더는 길이를 구하고 확대 및 축소하기 쉽습니다. 그렇기 때문에 먼저 컨트롤 포인트로 길이를 구한 뒤에, 이것과 슬라이더의 실제 길이의 비를 구해서 그 만큼 슬라이더의 끝을 이동시켰습니다.

일반적인 선형 슬라이더는 두 개의 컨트롤 포인트로 구성되어 있습니다. 여기서 시작 포인트를 p, 끝 포인트를 q라고 하면, 컨트롤 포인트만을 보았을 때 슬라이더는 (q-p)로 표현됩니다. 하지만 ||q-p||는 실제 길이와 차이가 있을 수 있기 때문에, 실제 길이와 ||q-p||의 비를 구해야 합니다. 실제 길이를 l, 비율을 r이라고 하면 r은

![a](http://chart.apis.google.com/chart?cht=tx&chl=r%20%3D%20%5Cfrac%7Bl%7D%7B%7C%7Cq-p%7C%7C%7D)  
로 구할 수 있습니다.  
이 때, 슬라이더의 실제 끝 점을 x라고 하면, 

![b](http://chart.apis.google.com/chart?cht=tx&chl=x%20%3D%20p%20%2B%20r%7C%7Cq-p%7C%7C)  
입니다.

## In case of old maps

구곡의 경우에는 Linear Slider가 점 두개로만 이루어지지 않은 경우도 있습니다. [Silver Forest - Tsurupettan [Hito's Insane]](https://osu.ppy.sh/beatmapsets/2626)의 예를 들어 보겠습니다. 이 맵에서

    88,88,37373,6,0,L|88:200|192:200|192:64|272:64,1,420

이와 같은 슬라이더는  

![Imgur](https://i.imgur.com/GDmjlge.png)  
로 나타납니다.

이를 해결하기 위해서, 먼저 컨트롤 포인트를 직선의 시작과 끝 집합으로 만들었습니다. 위의 예에서라면 [[(88, 88), (88, 200)], [(88, 200), (192, 200)], ...] 처럼 나타나겠네요. 그 후 각 직선의 길이를 순서대로 실제 슬라이더의 길이에서 빼되, 빼서 0 혹은 그 미만이 된다면 슬라이더를 비율에 맞추어 잘라주면 되겠습니다. 단, 마지막 직선은 늘릴 수도 있도록 합니다.
