---
title: 容器
sidebar_position: 4
---

# 容器模式

容器是把展示[元件](/internals/components)連線到 Redux store 和虛擬機器的層。容器選取元件需要的狀態，綁定它該派發的 action creator，並把這些作為 props 渲染給元件。本頁描述這個模式，並用真實容器做例子。

## 容器為什麼存在

展示元件把一切當作 props 接收，對 Redux 一無所知。這讓它們可複用、可測試，但總得有東西餵給它們正確的 props。那個東西就是容器。它待在 `src/containers/` 裡，每個已連接元件一個檔案，`react-redux` 的 `connect` 就在這裡使用。

這個拆分讓你不改元件就能改變狀態的儲存方式，也能透過不同的包裝，用不同資料（編輯器、播放器、測試）渲染同一個元件。

## 一個最小容器

`src/containers/turbo-mode.jsx` 是個緊湊的例子。它從 store 讀取 turbo 狀態，暴露一個呼叫 VM 的切換函式，並把兩者交給它的子節點：

```js
import {connect} from 'react-redux';

class TurboMode extends React.Component {
    toggleTurboMode () {
        this.props.vm.setTurboMode(!this.props.turboMode);
    }
    render () {
        const {children, vm, ...props} = this.props;
        return this.props.children(this.toggleTurboMode, props);
    }
}

const mapStateToProps = state => ({
    vm: state.scratchGui.vm,
    turboMode: state.scratchGui.vmStatus.turbo
});

export default connect(
    mapStateToProps,
    () => ({}) // omit dispatch prop
)(TurboMode);
```

兩個要素：

- **`mapStateToProps`** 選取狀態切片。編輯器狀態的讀取形式是 `state.scratchGui.<slice>`。它在每次 store 變化時執行，容器在選中的 props 變化時重新渲染。
- **`mapDispatchToProps`**（`connect` 的第二個參數）把 action creator 綁定到 `dispatch`。沒有東西要派發時，它回傳空物件，如上所示。

注意 VM 和其他值一樣是從狀態裡讀出來的。它是保存在 `vm` 切片裡的穩定物件引用，所以容器用 `state.scratchGui.vm` 拿到它，而不是匯入單例。

## 在更大的容器裡選取和派發

`src/containers/controls.jsx` 展示了常見的分工：容器實作點擊處理函式、呼叫 VM，並映射元件要顯示的執行時旗標。

```js
handleGreenFlagClick (e) {
    e.preventDefault();
    if (!this.props.isStarted) {
        this.props.vm.start();
    }
    this.props.vm.greenFlag();
}
```

它的 `mapStateToProps` 讀取 `vmStatus` 和 `tw`，`render` 把普通回呼傳給 `ControlsComponent`。元件永遠看不到 `dispatch`。

頂層容器 `src/containers/gui.jsx` 從狀態衍生出許多 props，常把巢狀切片壓成布林值：

```js
const mapStateToProps = state => ({
    activeTabIndex: state.scratchGui.editorTab.activeTabIndex,
    blocksTabVisible: state.scratchGui.editorTab.activeTabIndex === BLOCKS_TAB_INDEX,
    costumeLibraryVisible: state.scratchGui.modals.costumeLibrary,
    isFullScreen: state.scratchGui.mode.isFullScreen || state.scratchGui.mode.isEmbedded,
    vm: state.scratchGui.vm
    // ...
});
```

它的 `mapDispatchToProps` 包裝匯入的 action creator，好讓元件收到普通回呼：

```js
const mapDispatchToProps = dispatch => ({
    onSetStageSize: stageSize => dispatch(setStageSize(stageSize)),
    openSettingsModal: () => dispatch(openSettingsModal())
    // ...
});
```

模式總是一樣的：從擁有該切片的 reducer 裡匯入 action creator，包裝它，把回呼傳下去。

## 選擇器和 reducer 放在一起

與其到處讀取原始狀態形狀，reducer 檔案匯出選擇器函式，好讓衍生邏輯只待在一個地方。`gui.jsx` 從 `src/reducers/project-state.js` 匯入 `getIsError` 和 `getIsShowingProject`，並用 `state.scratchGui.projectState.loadingState` 呼叫它們。action creator 也以同樣方式從擁有該切片的 reducer 匯出。完整清單見[狀態管理](/internals/state)。

## 容器作為高階元件

有些容器不是簡單的 `connect` 包裝。`src/containers/blocks.jsx` 在自己的類別外面組合了幾個包裝：

```js
export default injectIntl(errorBoundaryHOC('Blocks')(
    connect(
        mapStateToProps,
        mapDispatchToProps
    )(LoadScratchBlocksHOC(Blocks))
));
```

每個包裝加一種行為：翻譯、錯誤邊界、積木庫的懶載入。編輯器的頂層元件也是這樣建構的，本地化、主題、專案取得和 VM 橋都組合在已連接 GUI 外面。這一組合在[架構](/internals/architecture)中描述。

上面的 `TurboMode` 是一個相關思路：渲染 prop 容器，把回呼和狀態提供給你給的任意子函式，而不是渲染一個固定元件。

## 實用規則

- 從 `state.scratchGui.vm` 讀取 VM；不要建立第二個實例。
- 衍生值放在 `mapStateToProps` 裡，不要放在元件狀態裡，除非那個值純粹是本地佈局。
- 元件只需要靜態 props 時，不要為它加容器；直接匯入元件。
- 記住 `mapStateToProps` 在每次派發時都會執行。store 已經用 `redux-throttle` 對高頻更新做了節流（見[狀態管理](/internals/state)），所以讓選擇器保持輕量。

## 另請參閱

- [元件](/internals/components)
- [狀態管理](/internals/state)
- [架構](/internals/architecture)
