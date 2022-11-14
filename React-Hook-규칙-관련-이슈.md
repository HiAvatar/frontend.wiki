# 1️⃣ 어쩌다 버그를 마주했는가

## 🔥 버그 상황 스크린샷
![에러 1](https://user-images.githubusercontent.com/76432731/191750756-228da265-15dd-4a4b-bf19-344af1c61b8f.png)
![에러 2](https://user-images.githubusercontent.com/76432731/191750765-f12da251-159a-4b69-baa2-78aeb1353f3c.png)
![에러 3](https://user-images.githubusercontent.com/76432731/191750769-0a35941f-029e-4bb7-ac72-2aec65541845.png)

## 📑 버그 상황 설명
`useGetAvatarQuery` Hook을 `MainSlider`컴포넌트에서 실행하려고 하니 해당 버그를 마주하게 되었다.

## 🐛 버그를 일으키는 코드
```tsx
export const MainSlider = ({ renderType }: MainSliderProps) => {
  const { data, isLoading, isError } = useGetAvatarQuery()
  if (isLoading || !data) {
    return <div>로딩중</div>
  }
  if (isError) {
    return <div>에러</div>
  }
  console.log(data)

  // swiper 관련
  SwiperCore.use([Navigation])
  const prevRef = useRef<HTMLButtonElement>(null)
  const nextRef = useRef<HTMLButtonElement>(null)
  const [swiperSetting, setSwiperSetting] = useState<Swiper | null>(null)
  useEffect(() => {
    // ... swiper 설정 관련
    }
  }, [swiperSetting])

  const [dummyData, setDummyData] = useState(avatarData[0].data.dummyData)
  const { avatarList, avatarDetailList, dispatch } = useAvatar()

  const avatarListHandler = () => {
    const data = Object.entries(dummyData) // 2차원 배열로 만들어주기
    data.pop() // 마지막 요소는 `backgroundList` 이므로 제거
    dispatch(changeAvatarList({ diff: data }))
  }

  const avatarDetailListHandler = (selectedAvatar: string) => {
    const data = avatarList.filter((avatar) => avatar[0] === selectedAvatar)
    dispatch(changeAvatarDetailList({ diff: data[0][1] }))
  }

  useEffect(() => {
    avatarListHandler()
  }, [])
```


# 2️⃣ 원인은 무엇인가

1. Console창에 찍힌 버그를 타고 들어가보니, React의 Hook 규칙을 지키지 않아서 생긴 문제인 것을 알 수 있었다.
2. 또 다른 버그를 보니 이전 렌더링 보다 더 많은 Hook이 렌더링 되고 있다는 것을 알 수 있었다.

## React Hook 규칙이란?
1. 최상위(at the Top Level)에서만 Hook을 호출해야 한다.
2. 오직 React 함수 내에서 Hook을 호출해야 한다.

- 간단하게 정리하면 원인은 `useGetAvatarQuery()`의 `data`가 성공적으로 로딩 되기 전의 렌더링 데이터와 `data`가 로딩 된 후의 렌더링 데이터가 다르다는 것이다.
- 이유는 `useGetAvatarQuery()`에 의해 발생한 `return`문에 의해 걸려서 해당 `return`문 아래에서 호출되던 Hook들이 정상적으로 작동하지 못하기 때문이었다

# 3️⃣ 어떤 시도를 해보았나

- Hook의 호출부를 함수의 최상단에 위치시키고, `return`문은 최대한 아래에 위치시켰다


# 4️⃣ 최종 해결 방법

- 해결 코드
```tsx
export const MainSlider = ({ renderType }: MainSliderProps) => {
  const [swiperSetting, setSwiperSetting] = useState<Swiper | null>(null)
  const prevRef = useRef<HTMLButtonElement>(null)
  const nextRef = useRef<HTMLButtonElement>(null)
  const { data: avatarData, isLoading, isError } = useGetAvatarQuery()
  const { avatarList, avatarDetailList, dispatch } = useAvatar()
  SwiperCore.use([Navigation])

  const avatarListHandler = () => {
    if (avatarData) {
      const data = Object.entries(avatarData.dummyData) // 2차원 배열로 만들어주기
      const backgroundList = data.pop() // 마지막 요소는 `backgroundList` 이므로 따로 보관
      dispatch(changeTotalAvatarData({ diff: avatarData }))
      dispatch(changeAvatarList({ diff: data }))
      dispatch(changeBackgroundList({ diff: backgroundList[1] }))
    }
  }

  const avatarDetailListHandler = (selectedAvatar: string) => {
    const data = avatarList.filter((avatar) => avatar[0] === selectedAvatar)
    dispatch(changeAvatarDetailList({ diff: data[0][1] }))
  }

  useEffect(() => {
    avatarData && avatarListHandler()
  }, [avatarData])

  // swiper 관련
  useEffect(() => {
    // ...swiper 관련
  }, [swiperSetting])

  if (isLoading || !avatarData) {
    return <div>로딩중</div>
  }

  if (isError) {
    return <div>에러</div>
  }
```