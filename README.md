# blood-ro

Romanian company codes, IBANs, ANAF company lookup and BNR exchange rates for [Blood](https://github.com/anomalyco/blood).

> Blood is pre-alpha and so is this. Tested with Blood 0.0.28 on Linux x86-64.

| Package | What it does | Capabilities |
|---|---|---|
| `ro` | Checks CUI and IBAN offline | none |
| `ro_net` | Asks ANAF about companies, downloads BNR rates | `.Process` (runs `curl`) |

## Add it

```sh
blood pkg add github:sirducu/blood-ro@v0.1.1 --path ro
blood pkg add github:sirducu/blood-ro@v0.1.1 --path ro_net --caps Process
```

## Check a CUI or an IBAN

```blood
let cui = ro.Cui.parse("RO14399840")?   // fails with .Format or .CheckDigit
let iban = ro.Iban.parse("RO49 AAAA 1B31 0075 9384 0000")?
assert iban.bank() == "AAAA"
```

A correct check digit only rules out typing mistakes. It does not prove that the company or account exists.

## Ask ANAF and BNR

```blood
provide { std.sys.Host, ro_net.Fetch.Curl } {
    let today = std.time.utc(std.time.Timestamp { ns: std.time.wall_ns() }).date
    if ro_net.anaf.lookup(cui, today)? is .Some(c) {
        // c.name, c.address, c.trade_register, c.vat_payer, c.inactive
    }
    let rates = ro_net.bnr.latest()?
    if rates.get("EUR") is .Some(eur) {
        let bani = eur.to_bani(100_00)?   // 100 euro in bani, in whole numbers
    }
}
```

- ANAF allows 100 codes per request and one request per second. `lookup_all` refuses more than 100 codes; spacing out the requests is up to you.
- In tests, provide `ro_net.Fetch.Fixed(200, body)` instead of `Fetch.Curl`.

**Why curl?** ANAF and BNR support TLS 1.2 at most, and Blood's own client speaks only TLS 1.3 ([anomalyco/blood#177](https://github.com/anomalyco/blood/issues/177)). When that changes, a layer without `curl` can replace this one.

## Personal data

The packages store and log nothing. Error values never contain the CUI or IBAN that was refused, and `Iban` cannot be printed by accident. A sole trader's CUI and a person's IBAN are still personal data, so an app that collects them has its own GDPR duties. There is no CNP support, on purpose.

## Try it

```sh
git clone https://github.com/sirducu/blood-ro && cd blood-ro
blood test
blood run ro_cli.main -- cui RO14399840
blood run ro_cli.main -- curs EUR
```

Not affiliated with ANAF, BNR or Anomaly. MIT licensed.
