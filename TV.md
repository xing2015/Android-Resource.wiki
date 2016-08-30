Tv里就比较多要处理，这里罗列下几个焦点处理函数
Activity
 
View currentView = getCurrentFocus();
 
ViewGroup View currentView = findFocus();
 
View currentView.focusSearch(direction);

找到指定方向最近的一个可获取焦点的view 如果没有返回null

setClickedAble
 
setFocusAble
 