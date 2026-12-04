#RTOS 

*RTOS* only come with a scheduler. It need a few more components to be a usable OS, e.g. file system.

*FreeRTOS* is 
* preemptive

## Task
- *Task* is function with infinite loop and never returns
- 4 Status
	- *Ready*
	- *Running*
	- *Blocked*
	- *Suspended*
- `xTaskCreate` with 6 parameters
	- method 
	- name
	- stack size
	- input
	- priority
	- handler
* ESP32 use __byte__, other use __word__
* __word__ size various depending on chip
* `vTaskDelete`
* `pdMS_TO_TICKS`
### Sleep
- `vTaskDelay` = task delay + required delay
- `vTaskDelayUntil` = required delay

Start from 0ms, assuming both `vTaskDelay` and `vTaskDelayUntil` sleeps 100ms, the task delay is 20ms,
task will start at 0, 120, 240,360 ms in `vTaskDelay`
task will start at 0, 100, 200, 300 ms in `vTaskDelayUntil`	
### Queue
Using `QueueHandle_t` to pass data between tasks.
 Blocking on a queue when tasks read empty queue (without wasting CPU)
  Blocking on a queue when tasks write to full queue (without wasting CPU)

```
QueueHandle_t q = xQueueCreate(5, sizeof(int));  // room for 5 ints

xQueueSend(q, &reading, portMAX_DELAY);     // blocks if the queue is full
xQueueReceive(q, &reading, portMAX_DELAY);  // blocks if the queue is empty
```

### Mutexes
Mutex protect a shared thing. Hold it as short as possible. ==🔴Next take mutex inside an interrupt==

## Scheduler
* __The highest-priority task that is *Ready* always runs__
* Bigger priority number means higher priority
* ==🔴Scheduler wakes up on very tick!!!!==
* Scheduler overhead is part of the 1 tick

## ISR
*ISR* is ==🟡interrupt service routine==. Interrupt pauses every task even highest priority tasks.

Three rules for ISRs:
1. Keep it tiny.  
2. Only call FreeRTOS functions whose name ends in `FromISR`.  
3. Never block. No delays, no mutexes, no `printf`.

```
void button_isr(void *arg) {
    BaseType_t woke = pdFALSE;
    xSemaphoreGiveFromISR(button_sem, &woke);
    portYIELD_FROM_ISR(woke);   // switch now if a more important task woke
}

void button_task(void *params) {
    for (;;) {
        xSemaphoreTake(button_sem, portMAX_DELAY);  // sleeps until the ISR fires
        handle_button();                            // slow work is fine here
    }
}
```
