# 코드 설명서
> 실제 실행화면 MP4로 남김.

## Background
- 백그라운드는 셰이더를 이용해서, 새로운 메테리얼을 만들었다.
- Render Queue를 현재 그림과 동일한 길이로 지정하면, 자연스러운 스크롤이 완성이 된다.
- MeshRender 를 반아오고, 매테리얼의 텍스쳐를 지정한 시간만큼의 속도로 이동시킨다.

- Background Render Code

`
public class Background_Render : MonoBehaviour
{
    private MeshRenderer render;

    private float offset;
    public float speed;

    // Start is called before the first frame update
    void Start()
    {
        render = GetComponent<MeshRenderer>();
    }

    // Update is called once per frame
    void Update()
    {
        offset += Time.deltaTime * speed;
        render.material.mainTextureOffset = new Vector2(offset, 0);
        }
 }   
`   


## 캐릭터``
- PinchZoom의 영향으로 크기가 커지고 작아짐.
- 스켈레톤 애니메이터로 구현됨.
- 장애물과 접촉 시, IsTrigger에 의해서 현재 사이즈와 장애물 사이즈를 비교함.
- 그 크기에 의해서 게임 종류 및 지속여부가 결정됨.
- 핀치줌은 터치판에 손가락이 2개 인풋되었을 때 => 손가락 2개의 이전위치와 현재 위치의 거리를 계산을 해서, Pinch Power 를 계산한다.
- 시간을 오래 버틸수록 점수를 받을 수 있다.

## UIUX
- 첫 화면 START 문구 이후에 레벨 선택을 할 수 있음
- Level1, 2, 3 + INF 모드가 있음.
-> 레벨당 다른 것은 장애물 속도와 생성되는 장애물의 종류차이.

- 게임 종료후에는 GameOver Scene이 뜨도록 함. 

## Obstacle
- 3가지 종류의 장애물로 구성됨. 모든 Random생성 형태로 구성되어 있음.
-> 투명장애물 : 잠시 생성된 위치가 보였다가, 사라짐
-> 돌진형 장애물 : 앞에서 돌진하는 장애물 => 장애물보다 몸을 키워야 통과
-> 낙하형 장애물 : 위에서 낙하하는 장애물 => 장애물보다 몸을 줄여야 통과
- 장애물의 생성위치는 고정임. 배경만 움직이고 실제로 캐릭터와 장애물은 움직이지 않기 때문임.

## TouchFlat
- 사용자의 PinchZoom 을 인식하는 대표공간
-> 이 외에도 어떤 공간이던 PinchZoom 이 Input 된다면 인식되도록 조정함

## SizeBar
- 유저가 현재 캐릭터의 크기를 가늠할 수 있는 사이즈바를 구성



