#### dependency chart generator
http://www.webgraphviz.com/

<br>

#### dependency 정보
```
digraph finite_state_machine {
	rankdir=LR;
	size="10,10";
	node [shape = doublecircle]; "App";
    node [shape = ellipse]; "Comment" "CommentEdit" "CommentList" "CommentMenu" "CommentWrite" "Excerpt" "Menu" "MenuEditUuid" "PostMenu" "PostMeta" "Search" "SearchBox" ;
	node [shape = rectangle]; "/tp.js" "moment" "nprogress" "shortid" "ramda" "../com/util.js" "/restful/api.js" "/redux/action.js" "/ext/shortcut.js" "/redux/reducer.js" "redux" "remarkable";
    node [shape = ellipse, style="filled", color="skyblue"]; "Post" "List" "Write" "Post" "Edit" "PostHistory" ;
    
    "App" -> "/ext/shortcut.js";
    "App" -> "/tp.js";
    "App" -> "redux";
    "App" -> "/redux/reducer.js";
    "App" -> "ramda";
    "App" -> "Post";
    "App" -> "PostHistory";
    "App" -> "Write";
    "App" -> "Edit";
    "App" -> "List";

    "Post" -> "/tp.js";
    "Post" -> "ramda";
    "Post" -> "moment";
    "Post" -> "remarkable";
    "Post" -> "/ext/shortcut.js";
    "Post" -> "CommentList";
    "Post" -> "CommentWrite";
    "Post" -> "PostMeta";
    "Post" -> "PostMenu";

    "PostHistory" -> "Excerpt";
    "PostHistory" -> "/tp.js";
    
    "List" -> "/tp.js";
    "List" -> "Menu";
    "List" -> "Search";
    
    "Write" -> "shortid";
    "Write" -> "/tp.js";
    "Edit" -> "/tp.js";
    
    "Comment" -> "/tp.js";
    "Comment" -> "moment";
    "Comment" -> "CommentMenu";
    "CommentEdit" -> "/tp.js";
    "CommentList" -> "/tp.js";
    "CommentList" -> "Comment";
    "CommentMenu" -> "/tp.js";
    "CommentMenu" -> "CommentEdit";
    "CommentWrite" -> "shortid";

    "Excerpt" -> "PostMenu";
    "Excerpt" -> "PostMeta";
    
    "Search" -> "SearchBox";
    "Menu" -> "MenuEditUuid";

    "/tp.js" -> "/restful/api.js";
    "/tp.js" -> "shortid";
    "/tp.js" -> "../com/util.js";
    "/tp.js" -> "nprogress";
    "/tp.js" -> "/redux/action.js";

    "Excerpt" -> "moment";
    "Excerpt" -> "ramda";
    "MenuEditUuid" -> "/tp.js";
    "MenuEditUuid" -> "shortid";
    "PostMenu" -> "/tp.js";
    "PostMeta" -> "/tp.js";

    "Search" -> "/ext/shortcut.js";
    "SearchBox" -> "/tp.js";
}
```

<br>

#### 결과
![결과](https://raw.githubusercontent.com/min9nim/anony/dev/public/docs/module_dependency.png)
