### 구현 설명

`useCache` 커스텀 훅을 이용하여 캐싱 처리, api 호출 시 결과값을 캐싱  

`addCache`에서 새롭게 캐시 될 값을 받아와서 **newCache**에 넣어준 다음 기존 cache state에 추가  
setTimeout을 통해 expiretime이 지나면 추가된 cache 삭제  

`getCache`에서 해당 key의 캐싱된 정보를 불러옴  
빠른 결과 확인을 위해 expiretime을 1분으로 고정  

```ts
// ...
export const useCache = () => {
  const [cache, setCache] = useState<CacheType[]>([]);

  const addCache = (key: string, value: SearchResultTypes[]) => {
    const newCache: CacheType = { key, value };
    setCache(prev => [...prev, newCache]);

    setTimeout(() => {
      setCache(prev => prev.filter(item => item.key !== newCache.key));
    }, ONE_MINUTE);
  };

  const getCache = (key: string) => {
    const curCache = cache.find(item => item.key === key);
    return curCache ? curCache.value : null;
  };

  return { addCache, getCache };
};

export default useCache;
```

**4. useCache 적용**  
만약 expiretime 내에 존재하는 데이터라면 새로 api를 호출 하지 않고 기존 캐싱된 값 출력  
expiretime이 벗어나서 삭제된 데이터라면 api 호출하고 결과값 캐싱  

```ts
const handleFetchSearchResult = async () => {
  // another code
  const data = getCache(search);
  if (data !== null) {
    setSearchResult(data);
    setIndex(-1);
    return;
  }
  const { data: result } = await searchApi(debouncedSearch);
  addCache(search, result);
  setSearchResult(result);
  setIndex(-1);
};
```

### 리팩토링

Cache 관심사 분리

```ts
import { ONE_MINUTE } from '../constants';

interface ISearchData {
  name: string;
  id: number;
}

export class SearchDataCache {
  private cache: {
    [key: string]: ISearchData[];
  } = {};

  private cacheTime: { [key: string]: number } = {};

  get(key: string) {
    return this.cache[key];
  }

  add(key: string, data: ISearchData[]) {
    this.cache[key] = data;
    this.cacheTime[key] = new Date().getTime() + ONE_MINUTE;
  }

  isCacheTimeValid(key: string) {
    const currentTime = new Date().getTime();
    return currentTime < this.cacheTime[key];
  }
}
```

Context api를 이용하여 의존성 주입 형태 설계 (SearchProvider)

```ts
// ...
const SearchContext = createContext<SearchContextType | null>(null);

export const useSearch = () => useContext(SearchContext);

export function SearchProvider({
  children,
  searchApi,
  cacheService,
}: React.PropsWithChildren<SearchProviderType>) {
  const [searchResult, setSearchResult] = useState<SearchResultTypes[]>([]);
  const [indexFocused, setIndexFocused] = useState<number>(-1);

  const getSearchResult = useCallback(
    async (search: string) => {
      if (search.trim() === '') {
        // search empty event
      }
      if (cacheService.isCacheTimeValid(search)) {
        // caching event
      }
      // search & add cache event
    },
    [cacheService, searchApi]
  );

  return (
    <SearchContext.Provider
      value={{ searchResult, setSearchResult, getSearchResult, indexFocused, setIndexFocused }}
    >
      {children}
    </SearchContext.Provider>
  );
}

export const useSearchState = () => {
  const state = useContext(SearchContext);
  if (!state) {
    throw new Error('SearchContextProvider not found');
  }
  return state;
};

```