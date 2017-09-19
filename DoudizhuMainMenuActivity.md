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
           Lgegao/laoyoupuker/games/doudizhu/activity/DoudizhuSelectNetworkModeActivity
               Lgegao/laoyoupuker/games/doudizhu/activity/dt .supre android.view.View&OnClickListener;->onClick()
           gegao/laoyoupuker/games/doudizhu/activity/DoudizhuSelectNetworkModeActivity;->BackPress(I)V
               ->setResult()  #退出