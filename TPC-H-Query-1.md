# TPC-H Query 1

### SQL
``` SQL
select
	l_returnflag,
	l_linestatus,
	sum(l_quantity) as sum_qty,
	sum(l_extendedprice) as sum_base_price,
	sum(l_extendedprice * (1 - l_discount)) as sum_disc_price,
	sum(l_extendedprice * (1 - l_discount) * (1 + l_tax)) as sum_charge,
	avg(l_quantity) as avg_qty,
	avg(l_extendedprice) as avg_price,
	avg(l_discount) as avg_disc,
	count(*) as count_order
from
	lineitem
where
	l_shipdate <= date '1998-12-01' - interval '90' day
group by
	l_returnflag,
	l_linestatus
order by
	l_returnflag,
	l_linestatus
```

### Generated Code by [17d31d1](../commit/f680b4b279c1709051ef7cc1b878dcbc7083f85b)
``` JavaScript
var pppppp_table, pppppp_i, pppppp_col_l_quantity, lineitem___l_quantity, pppppp_col_l_extendedprice, lineitem___l_extendedprice, pppppp_col_l_discount, lineitem___l_discount, pppppp_col_l_tax, lineitem___l_tax, pppppp_col_l_returnflag, lineitem___l_returnflag, pppppp_col_l_linestatus, lineitem___l_linestatus, pppppp_col_l_shipdate, lineitem___l_shipdate, disc_price_calc, charge_calc, ppp_map, ppp_key, ppp_group, ppp_i, ppp_values, ppp_iter, ppp_tuple, ppp_tupleKey, ppp_tupleValue, sum_qty, sum_base_price, sum_disc_price, sum_charge, sum_disc, count_order, avg_qty, avg_price, avg_disc, p_tuples, p_i, value;
p_tuples = [];
ppp_map = lf.structs.map.create();
pppppp_table = this.store.getTables().get('lineitem');
pppppp_col_l_quantity = pppppp_table.getColumns().get('l_quantity');
pppppp_col_l_extendedprice = pppppp_table.getColumns().get('l_extendedprice');
pppppp_col_l_discount = pppppp_table.getColumns().get('l_discount');
pppppp_col_l_tax = pppppp_table.getColumns().get('l_tax');
pppppp_col_l_returnflag = pppppp_table.getColumns().get('l_returnflag');
pppppp_col_l_linestatus = pppppp_table.getColumns().get('l_linestatus');
pppppp_col_l_shipdate = pppppp_table.getColumns().get('l_shipdate');
for (pppppp_i = 0; pppppp_i < pppppp_table.size(); pppppp_i++) {
    lineitem___l_quantity = pppppp_col_l_quantity.get(pppppp_i);
    lineitem___l_extendedprice = pppppp_col_l_extendedprice.get(pppppp_i);
    lineitem___l_discount = pppppp_col_l_discount.get(pppppp_i);
    lineitem___l_tax = pppppp_col_l_tax.get(pppppp_i);
    lineitem___l_returnflag = pppppp_col_l_returnflag[pppppp_i];
    lineitem___l_linestatus = pppppp_col_l_linestatus[pppppp_i];
    lineitem___l_shipdate = pppppp_col_l_shipdate.get(pppppp_i);
    if (lineitem___l_shipdate < 912470400000) {
        disc_price_calc = lineitem___l_extendedprice * (1 - lineitem___l_discount);
        charge_calc = lineitem___l_extendedprice * (1 - lineitem___l_discount) * (1 + lineitem___l_tax);
        ppp_key = '' + lineitem___l_returnflag + '+++' + lineitem___l_linestatus;
        if (!ppp_map.get(ppp_key)) {
            ppp_map.set(ppp_key, {});
        }
        ppp_group = ppp_map.get(ppp_key);
        if (ppp_group.sum_qty === undefined) {
            ppp_group.sum_qty = lineitem___l_quantity;
        } else {
            ppp_group.sum_qty = ppp_group.sum_qty + lineitem___l_quantity;
        }
        if (ppp_group.sum_base_price === undefined) {
            ppp_group.sum_base_price = lineitem___l_extendedprice;
        } else {
            ppp_group.sum_base_price = ppp_group.sum_base_price + lineitem___l_extendedprice;
        }
        if (ppp_group.sum_disc_price === undefined) {
            ppp_group.sum_disc_price = disc_price_calc;
        } else {
            ppp_group.sum_disc_price = ppp_group.sum_disc_price + disc_price_calc;
        }
        if (ppp_group.sum_charge === undefined) {
            ppp_group.sum_charge = charge_calc;
        } else {
            ppp_group.sum_charge = ppp_group.sum_charge + charge_calc;
        }
        if (ppp_group.sum_disc === undefined) {
            ppp_group.sum_disc = lineitem___l_discount;
        } else {
            ppp_group.sum_disc = ppp_group.sum_disc + lineitem___l_discount;
        }
        if (ppp_group.count_order === undefined) {
            ppp_group.count_order = 1;
        } else {
            ppp_group.count_order = ppp_group.count_order + 1;
        }
    }
}
ppp_iter = ppp_map.entries();
while ((ppp_tuple = ppp_iter.next().value) !== undefined) {
    ppp_tupleKey = ppp_tuple[0];
    ppp_tupleValue = ppp_tuple[1];
    ppp_values = ppp_tupleKey.split('+++');
    lineitem___l_returnflag = ppp_values[0];
    lineitem___l_linestatus = ppp_values[1];
    sum_qty = ppp_tupleValue.sum_qty;
    sum_base_price = ppp_tupleValue.sum_base_price;
    sum_disc_price = ppp_tupleValue.sum_disc_price;
    sum_charge = ppp_tupleValue.sum_charge;
    sum_disc = ppp_tupleValue.sum_disc;
    count_order = ppp_tupleValue.count_order;
    avg_qty = sum_qty / count_order;
    avg_price = sum_base_price / count_order;
    avg_disc = sum_disc / count_order;
    p_tuples.push({
        lineitem___l_returnflag: lineitem___l_returnflag,
        lineitem___l_linestatus: lineitem___l_linestatus,
        sum_qty: sum_qty,
        sum_base_price: sum_base_price,
        sum_disc_price: sum_disc_price,
        sum_charge: sum_charge,
        sum_disc: sum_disc,
        count_order: count_order,
        avg_qty: avg_qty,
        avg_price: avg_price,
        avg_disc: avg_disc
    });
}
p_tuples.sort(function (tuple1, tuple2) {
    if (tuple1.lineitem___l_returnflag < tuple2.lineitem___l_returnflag) {
        return -1;
    }
    if (tuple1.lineitem___l_returnflag > tuple2.lineitem___l_returnflag) {
        return 1;
    }
    if (tuple1.lineitem___l_linestatus < tuple2.lineitem___l_linestatus) {
        return -1;
    }
    if (tuple1.lineitem___l_linestatus > tuple2.lineitem___l_linestatus) {
        return 1;
    }
    return 0;
});
for (p_i = 0; p_i < p_tuples.length; p_i++) {
    lineitem___l_returnflag = p_tuples[p_i].lineitem___l_returnflag;
    lineitem___l_linestatus = p_tuples[p_i].lineitem___l_linestatus;
    sum_qty = p_tuples[p_i].sum_qty;
    sum_base_price = p_tuples[p_i].sum_base_price;
    sum_disc_price = p_tuples[p_i].sum_disc_price;
    sum_charge = p_tuples[p_i].sum_charge;
    sum_disc = p_tuples[p_i].sum_disc;
    count_order = p_tuples[p_i].count_order;
    avg_qty = p_tuples[p_i].avg_qty;
    avg_price = p_tuples[p_i].avg_price;
    avg_disc = p_tuples[p_i].avg_disc;
    this.results.push({
        lineitem___l_returnflag: lineitem___l_returnflag,
        lineitem___l_linestatus: lineitem___l_linestatus,
        sum_qty: sum_qty,
        sum_base_price: sum_base_price,
        sum_disc_price: sum_disc_price,
        sum_charge: sum_charge,
        sum_disc: sum_disc,
        count_order: count_order,
        avg_qty: avg_qty,
        avg_price: avg_price,
        avg_disc: avg_disc
    });
}
```