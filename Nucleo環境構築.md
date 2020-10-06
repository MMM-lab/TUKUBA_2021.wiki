###### tags:`software/hardware`

# Nucleo環境構築

## mbed アカウントを作り，コンパイル環境を用意する
https://www.mbed.com/en/
にアクセスしてアカウントを作成

## Nclueo開発環境
続いてmbed内のNUCLEO-F401RE のページ
（https://os.mbed.com/platforms/ST-Nucleo-F401RE/ ） へ行き，“</> Open MbedCompiler”をクリックします．すると，開発環境のページに移動します．

## ST-Link driverのインストール(USB 経由でシリアル通信をする)
NUCLEO ボードには，“ST-Link”という書き込み回路が含まれています．この ST-Linkを経由して，PC とシリアル通信をすることができます．ST-Link 経由でシリアル通信をするためには，PC に ST-Link のドライバをインストールする必要があります．

## ST-Link driverをダウンロードする
以下のサイトにアクセスしてget softwareをクリック. からのaccceptしてに「姓」，「名」，「メールアドレス」を入力してDownloadボタンをクリック.
https://www.st.com/en/development-tools/stsw-link009.html

## ST-Link driverをインストールする
さきほどダウンロードしたファイルは圧縮されているので，展開しておきます．展開したフォルダの中には，“dpinst_x86.exe”おび“dpinst_amd64.exe”という実行ファイルがあります．32bit OS を使用している場合は dpinst_x86.exe を，64bit OSを使用している場合は dpinst_amd64.exe をダブルクリックしてインストーラを起動します．

## Tera Termをインストールする(ある場合は飛ばしてOK)
以下からDownload
https://ja.osdn.net/projects/ttssh2/releases/70691

## PCとマイコン間のシリアル通信テスト
先ほどの開発環境のページで新規ボタンを押して, プラットフォームはNUCLEO-F401RE, テンプレートにmbed OS Binkly LED Helloworldを選択, プログラム名は適当なものにしてOKボタンを押す.

![](https://i.imgur.com/5l38iRB.png)

“main.cpp”をダブルクリックすると，ソース・コードの編集画面が開きます．

main.cppに以下のコードを貼り付けます.

```
#include "mbed.h"
DigitalOut myled(LED1);
Serial uart_usb(USBTX, USBRX); //UART (over USB)

int main() {

    //UART initialization
    uart_usb.baud(115200);
    uart_usb.format(8, Serial::None, 1); 

    //loop   
    while(1)
    {
        myled = !myled;
        uart_usb.printf("Hello, World!\r\n");
        wait(1);
    }
}
```

問題なくコンパイルが完了するとバイナリ・ファイルが生成されるので，デスクトップなどの分かりやすい場所にダウンロードしておきます．

## バイナリ・ファイルをマイコンに書き込む
NUCLEO-F401REボードをUSBケーブルでPCに接続すると，外部メモリ・デバイスとして認識されます．“NODE_F401RE”に対して，さきほど保存したバイナリ・ファイルをドラッグ&ドロップすると，マイコンにプログラムが書き込まれます．

## Tera Term で受信する
続いて，USB 経由でシリアル・データが PC へ伝送されている様子を，Tera Term で確認してみます．シリアル通信を選択して, ポートに“STMicroelectronics STLink Virtual COM Portを選択.

続いて，シリアル・ポートの設定をします．メニュー・バーから「設定」をクリックし，
「シリアルポート」をクリック

先ほど書いたプログラムに合わせて，「スピード」は“115200”，「データ」は“8 bit”，「パリティ」は“none”，「ストップビット」は“1 bit”を選びます．

以上の設定のもとで，1秒間に1回“Hello, World!”という文字列データが送信されていることが確認できれば成功です

# Rotary Encoder
以下のコードを上記のやり方でコンパイルして生成されたバイナリファイルをNUCLEOにドラック＆ドロップして実行してみてください. プログラムのコード自体はコンパイルに成功しているので, あとは実際にプログラムのコードに書いてある通りの配線で繋げば動かすことが出来ると思います.
コードに対する説明を以下に記述します. まずは全体のコードを以下に示します.

```
//=========================================================
//MPU board:  NUCLEO-F401RE
//Motor driver: TA7291P x 2
//=========================================================
/*  Nucleo-F401RE   */
#include "mbed.h"
#include "math.h"

Serial pc(USBTX, USBRX);


///* ROS */
//#include <ros.h>
//#include <std_msgs/Int32MultiArray.h>
//#include <std_msgs/Float32MultiArray.h>
//#include <ros/time.h>
//
///* ROS */
//ros::NodeHandle  nh;
//std_msgs::Int32MultiArray encoder_data;
//ros::Publisher encoder_pub("encoder", &encoder_data);

//=========================================================
// ロータリーエンコーダの出力を受けるためにBusInクラスを使用して
// I/Oポートを入力として設定
BusIn encoder_bus(PC_11, PD_2); //Encoder (LSB to MSB)
// モータードライバ
DigitalOut IN1(PC_8);   //TA7291P IN1
DigitalOut IN2(PC_6);   //TA7291P IN2
// モーター制御のためのPWM出力
PwmOut motor(PC_9);     //TA7291P Vref

//=========================================================
// タイマー割込み処理
// ロータリーエンコーダの値を監視するポーリング処理
Ticker timer1; //for rotary encoder

//=========================================================
// ロータリーエンコーダに関する変数
// ロータリーエンコーダの出力を確認する時間間隔
int rotary_encoder_update_rate = 25; //usec
// ロータリーエンコーダの1回転あたりのパルス数
int rotary_encoder_resolution = 100;
// ロータリーエンコーダの回転数を保持. 1回転で400増加
int encoder_value = 0;
// ロータリーエンコーダの位相を求めるためのテーブル
int table[16] = {0, 1, -1, 0,  -1, 0, 0, 1,  1, 0, 0, -1,  0, -1, 1, 0};
// 現時刻でのロータリーエンコーダの角度を保持
float rotation_angle;
// 前時刻でのロータリーエンコーダの角度を保持
float pre_rotation_angle = 0.0;
// 現時刻でのロータリーエンコーダの角速度を保持
float rotation_angular_velocity;

//=========================================================
// モーターの制御周期
float feedback_rate = 0.01; //sec
// 計算によって求めたモーターの出力電圧(今回は決め値)
float motor_value = 0;
// PWM出力のパルス幅(0~100で指定する)
int pwm_width = 0;
// モーターの回転方向(1なら正転, 2なら反転)
int motor_direction = 1;
// モーター出力電圧に加えるオフセット値(摩擦トルクを相殺するために用いる)
float motor_offset = 0.17; //volt

//=========================================================
//Rotary encoder polling function
//It takes 4usec. (NUCLEO-F401RE 84MHz)
//=========================================================
// ロータリーエンコーダの角度を測定
void rotary_encoder_check()
{  
    static int code; 
    //check the movement
    code = ( (code<<2) +  int(encoder_bus) ) & 0xf ;
    //update the encoder value
    int value = -1 * table[code];
    encoder_value += value;
    
    // 左右のエンコーダ値をpublishする
    //encoder_data.data[0] = encoder_value;
//    encoder_data.data[1] = encoder_value; 
//    encoder_pub.publish(&encoder_data);
    return;
}

//void encoder_init()
//{
//    /* ROS */
//    encoder_data.data_length = 2;
//    encoder_data.data        = (int32_t *)malloc(sizeof(int32_t)*2);
//    encoder_data.data[0]     = 0;
//    encoder_data.data[1]     = 0;
//
//    //nh.getHardware()->setBaud(230400);
//    nh.initNode();
//    //nh.subscribe(cmdmotorspeed_sub);
//    nh.advertise(encoder_pub);
//}

//=========================================================
// Main
//=========================================================
int main() {   
    pc.baud(115200);    
    //-------------------------------------------
    //Rotary encoder initialization
    //-------------------------------------------
   // encoder_init();
    encoder_value = 0;  

    //-------------------------------------------
    //Motor driver intialization
    //-------------------------------------------
    IN1 = 0; //motor stop
    IN2 = 0; //motor stop
    motor.period_us(100);   //10 kHz pulse
    motor.pulsewidth_us(0); //0 to 100

    //-------------------------------------------  
    //Timer
    //-------------------------------------------  
    //timer1: rotary encoder polling, 40 kHz
    timer1.attach_us(&rotary_encoder_check, rotary_encoder_update_rate);
 
    //===========================================
    //Main loop
    //it takes 700 usec (calculation)
    //===========================================    
    while(1)
    {
        rotation_angle            = encoder_value * (2*3.14f)/(4*rotary_encoder_resolution);
        rotation_angular_velocity = (rotation_angle - pre_rotation_angle) / feedback_rate;
        pc.printf("%f %f %d \r\n",rotation_angle,rotation_angular_velocity,encoder_value);

        //---------------------------------------
        //Motor control
        //---------------------------------------
        // 本来この値は何かしらの制御則によって算出されるべき
        motor_value = 0.01f;
        
        //offset
        if(motor_value > 0)
        {
            motor_value += motor_offset;   
        }
        if(motor_value < 0)
        {
            motor_value -= motor_offset;    
        }
        
        //calculate PWM pulse width
        pwm_width = int( motor_value*100.0f/3.3f );
        
        //drive the motor in forward
        if(pwm_width>=0)
        {
            //over voltage
            if(pwm_width>100)
            {
                pwm_width = 100;    
            }         
            //to protect TA7291P
            if(motor_direction == 2)
            {
                /* TA7291Pのデータシートには, モータの回転方向を
                反転させる場合は100usだけIN1 = 0, IN2 = 0とする
                デッドタイムを入れて回路が燃えるのを防ぐ必要がある*/ 
                IN1 = 0;
                IN2 = 0;
                wait(0.0001); //wait 100 usec    
            }        
            //forward
            IN1 = 1;
            IN2 = 0;
            
            motor.pulsewidth_us(pwm_width);
            motor_direction = 1;
        }      
        //drive the motor in reverse
        else
        {
            //calculate the absolute value
            pwm_width = -1 * pwm_width;

            //over voltage
            if(pwm_width>100)
            {
                pwm_width = 100;    
            }
            //to protect TA7291P
            if(motor_direction == 1)
            {
                /* TA7291Pのデータシートには, モータの回転方向を
                反転させる場合は100usだけIN1 = 0, IN2 = 0とする
                デッドタイムを入れて回路が燃えるのを防ぐ必要がある*/ 
                IN1 = 0;
                IN2 = 0;
                wait(0.0001); //wait 100 usec    
            }
            //reverse
            IN1 = 0;
            IN2 = 1;

            motor.pulsewidth_us(pwm_width);
            motor_direction = 2;          
        }
        // prepare for the next calculation of theta2_dot
        pre_rotation_angle = rotation_angle;
        // wait 
        wait(feedback_rate);    
    }    
}
```
## BusIn - バス入力
https://os.mbed.com/users/okini3939/notebook/BusIn_jp/

## DigitalOut - デジタル出力
https://os.mbed.com/users/okini3939/notebook/DigitalOut_jp/

## PwmOut
https://os.mbed.com/users/okini3939/notebook/PwmOut_jp/

## Ticker - 繰り返しタイマー割込み
https://os.mbed.com/users/okini3939/notebook/ticker_jp/

## TA7291Pの使い方
https://www.petitmonte.com/robot/motor_driver_ta7291p.html
