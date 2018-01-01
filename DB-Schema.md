data fields cryptowatch for 15m/1h/2h/4h/1d Table  //pairname = btcusd


[pairname, market, close_time, open_price, high_price, low_price, close_price, volume ]

``
CREATE TABLE public."1h_candels"
(
    pairname character varying(10),
    market character varying(20),
    close_time bigint,
    open_price real,
    high_price real,
    low_price real,
    close_price real,
    volume real
)
WITH (
    OIDS = FALSE
);

ALTER TABLE public."1h_candels"
    OWNER to denielhorvatic;
``