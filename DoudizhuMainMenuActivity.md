DoudizhuMainMenuActivity;
    ->k:Lgegao/laoyoupuker/games/doudizhu/activity/cp .super Landroid.os.handler

DoudizhuMainMenuView::
    ->onTouchEvent()
        ->checkMenuButtonsUp()
        ->m->sendMessage():Landroid.os.handler, -m = DoudizhuMainMenuActivity;->k
    
Lgegao/laoyoupuker/games/doudizhu/activity/cp;
    Lgegao/laoyoupuker/games/doudizhu/activity/cp;->handleMessage()
        # 选择网络模式
        Lgegao/laoyoupuker/games/doudizhu/activity/DoudizhuMainMenuActivity;->startActivityForResult()
           Lgegao/laoyoupuker/games/doudizhu/activity/DoudizhuSelectNetworkModeActivity
               Lgegao/laoyoupuker/games/doudizhu/activity/dt .supre android.view.View&OnClickListener;->onClick()
                   gegao/laoyoupuker/games/doudizhu/activity/DoudizhuSelectNetworkModeActivity;->BackPress(I)V
                       ->setResult()  #退出
               Lgegao/laoyoupuker/games/doudizhu/activity/du .supre android.view.View$OnClickListener;->onClick()
                   Lgegao/laoyoupuker/games/doudizhu/activity/DoudizhuSelectNetworkModeActivity;->openBluetooth()V
                       this->registerBroadcastReceiver(j,"android.bluetooth.adapter.action.STATE_CHANGED"), # j = new Lgegao/laoyoupuker/games/doudizhu/activity/dr .supre L..broadcastreveiver
                   Lgegao/laoyoupuker/games/doudizhu/activity/dr;->onReceive()
                       Lgegao/laoyoupuker/games/doudizhu/activity/DoudizhuSelectNetworkModeActivity;->BackPress(I)  # 模式选择窗体设置结果为1，蓝牙等于1，wifi等于2
                       返回到:
                       Lgegao/laoyoupuker/games/doudizhu/activity/DoudizhuMainMenuActivity;->OnActivityResult()
                           Lgegao/laoyoupuker/games/doudizhu/activity/DoudizhuMainMenuActivity;->startBluetoothService()V
                               ->startService# Lgegao/laoyoupuker/games/doudizhu/activity/DoudizhuBluetoothService
                               ->bindService(L...ei .implement .implements Landroid/content/ServiceConnection;) 
                           Lei;->onServiceConnected()
                               Lgegao/laoyoupuker/games/doudizhu/activity/DoudizhuServerListActivity;->startActivityBluetooth()

# 服务器列表窗体::创建房间
gegao/laoyoupuker/games/doudizhu/activity/DoudizhuServerListActivity;->startGameServer()V
    Lgegao/laoyoupuker/games/doudizhu/activity/DoudizhuBluetoothService;->startServer()V