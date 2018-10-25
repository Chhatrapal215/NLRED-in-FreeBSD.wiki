## RED
* Average queue size (avg) is calculated using an exponential weighted (w_q) moving average function.
   
   `avg  <-  (1-w_q) * avg + w_q * q_size` 
* if `avg < min_th`, the packet is enqueued.
* If `avg > max_th`, the packet is dropped. 
* Otherwise, the packet is dropped with **probability P** function of avg.

  `P = max_p*(avg - min_th)/(max_th - min_th)`
## GRED
*  In the original RED, the packet dropping probability is set to 1 when `avg > max_th`.

*  In Gentle RED the packet dropping probability increases linearly from max_p to 1 when avg increases from max_th to
2max_th.
## ARED 
* In Adaptive RED, the `max_p` value is adjusted according to the traffic load.
## NLRED
* Average queue size (avg) is calculated using an exponential weighted (w_q) moving average function.
   
   `avg  <-  (1-w_q) * avg + w_q * q_size` 
* if `avg < min_th`, the packet is enqueued.
* If `avg > max_th`, the packet is dropped. 
* Otherwise, the packet is dropped with **probability P** function of avg.

  `P = (max_p')*(((avg - min_th)/(max_th - min_th))^2)`

    `max_p'= 1.5 * max_p`