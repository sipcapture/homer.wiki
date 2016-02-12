

## Kamailio HEP-Stats Example
```
event_route[xhttp:request] {
        set_reply_close();
        set_reply_no_connect();

        $(avp(x)[0]) = 'interval';
        $(avp(x)[1]) = 'streams';
        $(avp(x)[3]) = 'packets';
        $(avp(x)[4]) = 'lost';
        $(avp(x)[5]) = 'late';
        $(avp(x)[6]) = 'lost_perc';
        $(avp(x)[7]) = 'late_perc';
        $(avp(x)[8]) = 'out_of_seq';
        $(avp(x)[9]) = 'delay_min';
        $(avp(x)[10]) = 'delay_max';

        #{ "timestamp": 1455196990, "interval": 10, "streams": 2, "packets": 1000, "lost": 0, "late": 0, "lost_perc": 0.000000, "late_perc": 0.000000,
        #"out_of_seq": 0, "delay_min": 41580, "delay_max": 19970578, "type": "rtp_stat" }
        xlog("L_WARN", "HTTP request received on $Rp, $hu\n");
        if($hu =~ "/api/v1/stats/push") {
                xlog("L_WARN", "HTTP body: $rb\n");
                $var(json) = $rb;
                jansson_get("type", $var(json), "$var(n)");
                xlog("L_WARN","Type is $var(n)");
                if($var(n) == "rtp_stat") {
                         $var(i) = 0;
                         while(is_avp_set("$(avp(x)[$var(i)])")) {

                                  xlog("L_INFO", "Array value [$var(i)]: $(avp(x)[$var(i)])\n");
                                  jansson_get("$(avp(x)[$var(i)])", $var(json), "$var(d)");
                                  $var(n) = $(var(d){s.int});
                                  if($sht(d=>generic::$(avp(x)[$var(i)])) == $null) $sht(d=>generic::$(avp(x)[$var(i)])) = $var(n);
                                  else $sht(d=>generic::$(avp(x)[$var(i)])) = ($sht(d=>generic::$(avp(x)[$var(i)])) + $var(n))/2;
                                  #xlog("L_WARN", "DDDD: generic::$(avp(x)[$var(i)]) = $sht(d=>generic::$(avp(x)[$var(i)])) = $var(n)");

                                  $var(i) = $var(i) + 1;
                         }
          }


                xhttp_reply("200", "Ok", "done", "");
                exit;
        }

        xhttp_reply("403", "Forbidden", "", "");
        exit;
}
```