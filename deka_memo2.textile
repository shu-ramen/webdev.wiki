testDjango.    : 単なる入れ物
├── manage.py  : Djangoプロジェクトを操作するためのコマンド
└── testDjango : プロジェクトの本体. Import の時に使用する名前でもある
    ├── __init__.py : このディレクトリがライブラリであることを宣言するファイル
    ├── settings.py : このプロジェクトの設定ファイル
    ├── urls.py     : URL宣言
    └── wsgi.py     : WSGI互換のあるサーバーでプロジェクトを動かすためのエントリーポイント