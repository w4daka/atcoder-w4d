## デバッガの使いかた

 1. in.txtに入力を置く
 2. buildする。<Space>bd
 3. nvim main.cpp
 4. ブレークポイントを置きたいところにカーソルを合わせて <Space>db
 5. F5 → Launch (lldb) → a.out と入力
 6. 8 行目で止まったら、左の Scopes に A と B の値が出ます

 止まった後は:

 - F10 : 1行進む
 - F11 : 関数の中へ
 - Shift+F11 : 関数から出る
 - F5 : 次のブレークポイントへ
 - Ctrl-h/j/k/l : ペイン移動
