Current RTP packet types used by UltraGrid are following:
<dl>
<dt>20</dt>
    <dd>video</dd>
<dt>21</dt>
    <dd>audio<dd>
<dt>22</dt>
    <dd>video with LDGM<dd>
<dt>24</dt>
    <dd>encrypted video<dd>
<dt>25</dt>
    <dd>encrypted audio<dd>
<dt>27</dt>
    <dd>video with Reed-Solomon<dd>
<dt>28</dt>
    <dd>encrypted video with LDGM<dd>
<dt>29</dt>
    <dd>encrypted video with Reed-Solomon<dd>
</dl>

Other packet types may be also used by UltraGrid in compatible mode - 0, 8, 26 (defined by RFC 3551), 96 (for H.264) and 97 (audio), both defined by SDP.

Definition in UltraGrid code can be found in [rtp_type.h](https://github.com/CESNET/UltraGrid/blob/master/src/rtp/rtp_types.h). Documentation for individual packet formats is [here](https://github.com/CESNET/UltraGrid/wiki/Development#packet-formats).