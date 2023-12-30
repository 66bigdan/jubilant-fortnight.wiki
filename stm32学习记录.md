int main(void)
{
    uint8_t t = 0;

    HAL_Init();                         /* 初始化HAL库 */
    sys_stm32_clock_init(RCC_PLL_MUL9); /* 设置时钟, 72Mhz */
    delay_init(72);                     /* 延时初始化 */
    usart_init(115200);                 /* 串口初始化为115200 */
    led_init();                         /* 初始化LED */
    tpad_init(6);                       /* 初始化触摸按键 */

    while (1)
    {
        if (tpad_scan(0))
        {
            LED1_TOGGLE(); /* LED1翻转 */
        }

        t++;
        if (t == 15)
        {
            t = 0;
            LED0_TOGGLE(); /* LED0翻转 */
        }

        delay_ms(10);
    }
}
