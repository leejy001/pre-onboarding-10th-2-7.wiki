### 구현 설명
`handleKeyDown` 함수를 이용하여 키보드로 추천 검색어 검색 가능  
**ArrowUp**, **ArrowDown**으로 이동하고 **enter**로 해당 추천 검색어 검색, **esc**로 종료  
추천 검색어 검색시 배열 인덱싱을 비교하여 현재 focusing 되고 있는 검색어를 검색하도록 구현

**why?**  
질병 정보의 id를 이용하지 않고 배열 인덱싱을 통해 추천 검색어 검색 기능을 넣은 이유  
해당 서비스를 사용하는 사용자가 개입하여 정보를 수정하거나 삭제항 가능성이 매우 적기 때문에 배열 인덱싱으로 처리해도 충분하다고 판단

```ts
const handleKeyDown = (event: React.KeyboardEvent) => {
  if (event.nativeEvent.isComposing) {
    return;
  }
  if (searchResult.length > 0) {
    switch (event.key) {
      case 'Enter':
        if (searchResult.filter((item, idx) => idx === index)[0])
          setSearch(searchResult.filter((item, idx) => idx === index)[0].name);
        break;
      case 'ArrowDown':
        setIndex(index + 1);
        if (autoRef.current?.childElementCount === index + 1) setIndex(0);
        break;
      case 'ArrowUp':
        setIndex(index - 1);
        if (index <= 0) {
          setSearchResult([]);
          setIndex(-1);
        }
        break;
      case 'Escape':
        setSearchResult([]);
        setIndex(-1);
        break;
    }
  }
};
```

### 리팩토링

키보드 이벤트 함수 분리

```ts
const handleEnterKey = () => {
  if (searchResult.filter((item, idx) => idx === indexFocused)[0])
    setSearch(searchResult.filter((item, idx) => idx === indexFocused)[0].name);
};
const handleArrowUpKey = () => {
  if (indexFocused <= 0) {
    setIndexFocused(searchResult.length - 1);
  } else {
    setIndexFocused(prev => prev - 1);
  }
};
const handleArrowDownKey = () => {
  if (indexFocused === searchResult.length - 1) {
    setIndexFocused(0);
  } else {
    setIndexFocused(prev => prev + 1);
  }
};
const handleEscapeKey = () => {
  setSearchResult([]);
  setSearch('');
  setIndexFocused(INITIAL_FOCUS_INDEX);
};
```

Key-Value를 이용한 매핑

```ts
const handleKeyDown = (event: React.KeyboardEvent<HTMLInputElement>) => {
  const functionFor: { [key: string]: () => void } = {
    Enter: handleEnterKey,
    ArrowUp: handleArrowUpKey,
    ArrowDown: handleArrowDownKey,
    Escape: handleEscapeKey,
  };

  if (event.nativeEvent.isComposing) return;
  if (searchResult.length === 0 || !Object.keys(functionFor).includes(event.code)) return;

  return functionFor[event.key]();
};
```

마우스 호버 이벤트 연동

```ts
const handleMouseOver = (e: React.MouseEvent<HTMLLIElement>) => {
  const { index } = e.currentTarget.dataset;
  if (index === undefined) return;
  if (+index === indexFocused) return;
  setIndexFocused(+index);
};
```