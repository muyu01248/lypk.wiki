DoudizhuMainMenuActivity;
    ->k:Lgegao/laoyoupuker/games/doudizhu/activity/cp .super Landroid.os.handler

DoudizhuMainMenuView::
    ->onTouchEvent()
        ->checkMenuButtonsUp()
        ->m->sendMessage():Landroid.os.handler, -m = DoudizhuMainMenuActivity;->k
    
gegao/laoyoupuker/games/doudizhu/activity/cp;
    ->handleMessage()
        # 选择网络模式
        ->startActivityForResult()