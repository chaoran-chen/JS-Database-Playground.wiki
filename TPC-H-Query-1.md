# TPC-H Query 1

### SQL:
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

### Generated Code by [f680b4b](../commit/f680b4b279c1709051ef7cc1b878dcbc7083f85b)
``` JavaScript
var pppp_table, pppp_i, pppp_col_l_quantity, lineitem___l_quantity, pppp_col_l_extendedprice, var pppp_table, pppp_i, pppp_col_l_quantity, lineitem___l_quantity, pppp_col_l_extendedprice, lineitem___l_extendedprice, pppp_col_l_discount, lineitem___l_discount, pppp_col_l_tax, lineitem___l_tax, pppp_col_l_returnflag, lineitem___l_returnflag, pppp_col_l_linestatus, lineitem___l_linestatus, pppp_col_l_shipdate, lineitem___l_shipdate, pp_map, pp_key, pp_group, pp_i, pp_values, pp_iter, pp_tuple, pp_tupleKey, pp_tupleValue, sum_qty, sum_base_price, sum_disc_price, sum_charge, avg_qty, avg_price, avg_disc, count_order, p_tuples, p_i, value;
p_tuples = [];
pp_map = lf.structs.map.create();
pppp_table = this.store.getTables().get('lineitem');
pppp_col_l_quantity = pppp_table.getColumns().get('l_quantity');
pppp_col_l_extendedprice = pppp_table.getColumns().get('l_extendedprice');
pppp_col_l_discount = pppp_table.getColumns().get('l_discount');
pppp_col_l_tax = pppp_table.getColumns().get('l_tax');
pppp_col_l_returnflag = pppp_table.getColumns().get('l_returnflag');
pppp_col_l_linestatus = pppp_table.getColumns().get('l_linestatus');
pppp_col_l_shipdate = pppp_table.getColumns().get('l_shipdate');
for (pppp_i = 0; pppp_i < pppp_table.size(); pppp_i++) {
    lineitem___l_quantity = pppp_col_l_quantity.get(pppp_i);
    lineitem___l_extendedprice = pppp_col_l_extendedprice.get(pppp_i);
    lineitem___l_discount = pppp_col_l_discount.get(pppp_i);
    lineitem___l_tax = pppp_col_l_tax.get(pppp_i);
    lineitem___l_returnflag = pppp_col_l_returnflag[pppp_i];
    lineitem___l_linestatus = pppp_col_l_linestatus[pppp_i];
    lineitem___l_shipdate = pppp_col_l_shipdate.get(pppp_i);
    if (lineitem___l_shipdate < 912470400000) {
        pp_key = '' + lineitem___l_returnflag + '+++' + lineitem___l_linestatus;
        if (!pp_map.get(pp_key)) {
            pp_map.set(pp_key, {});
        }
        pp_group = pp_map.get(pp_key);
        if (pp_group.sum_qty === undefined) {
            pp_group.sum_qty = lineitem___l_quantity;
        } else {
            pp_group.sum_qty = pp_group.sum_qty + lineitem___l_quantity;
        }
        if (pp_group.sum_base_price === undefined) {
            pp_group.sum_base_price = lineitem___l_extendedprice;
        } else {
            pp_group.sum_base_price = pp_group.sum_base_price + lineitem___l_extendedprice;
        }
        if (pp_group.sum_disc_price === undefined) {
            pp_group.sum_disc_price = lineitem___l_extendedprice * (1 - lineitem___l_discount);
        } else {
            pp_group.sum_disc_price = pp_group.sum_disc_price + lineitem___l_extendedprice * (1 - lineitem___l_discount);
        }
        if (pp_group.sum_charge === undefined) {
            pp_group.sum_charge = lineitem___l_extendedprice * (1 - lineitem___l_discount) * (1 + lineitem___l_tax);
        } else {
            pp_group.sum_charge = pp_group.sum_charge + lineitem___l_extendedprice * (1 - lineitem___l_discount) * (1 + lineitem___l_tax);
        }
        if (pp_group.avg_qty___sum === undefined) {
            pp_group.avg_qty___sum = lineitem___l_quantity;
            pp_group.avg_qty___count = 1;
        } else {
            pp_group.avg_qty___sum = pp_group.avg_qty___sum + lineitem___l_quantity;
            pp_group.avg_qty___count = pp_group.avg_qty___count + 1;
        }
        if (pp_group.avg_price___sum === undefined) {
            pp_group.avg_price___sum = lineitem___l_extendedprice;
            pp_group.avg_price___count = 1;
        } else {
            pp_group.avg_price___sum = pp_group.avg_price___sum + lineitem___l_extendedprice;
            pp_group.avg_price___count = pp_group.avg_price___count + 1;
        }
        if (pp_group.avg_disc___sum === undefined) {
            pp_group.avg_disc___sum = lineitem___l_discount;
            pp_group.avg_disc___count = 1;
        } else {
            pp_group.avg_disc___sum = pp_group.avg_disc___sum + lineitem___l_discount;
            pp_group.avg_disc___count = pp_group.avg_disc___count + 1;
        }
        if (pp_group.count_order === undefined) {
            pp_group.count_order = 1;
        } else {
            pp_group.count_order = pp_group.count_order + 1;
        }
    }
}
pp_iter = pp_map.entries();
while ((pp_tuple = pp_iter.next().value) !== undefined) {
    pp_tupleKey = pp_tuple[0];
    pp_tupleValue = pp_tuple[1];
    pp_values = pp_tupleKey.split('+++');
    lineitem___l_returnflag = pp_values[0];
    lineitem___l_linestatus = pp_values[1];
    sum_qty = pp_tupleValue.sum_qty;
    sum_base_price = pp_tupleValue.sum_base_price;
    sum_disc_price = pp_tupleValue.sum_disc_price;
    sum_charge = pp_tupleValue.sum_charge;
    avg_qty = pp_tupleValue.avg_qty___sum / pp_tupleValue.avg_qty___count;
    avg_price = pp_tupleValue.avg_price___sum / pp_tupleValue.avg_price___count;
    avg_disc = pp_tupleValue.avg_disc___sum / pp_tupleValue.avg_disc___count;
    count_order = pp_tupleValue.count_order;
    p_tuples.push({
        lineitem___l_returnflag: lineitem___l_returnflag,
        lineitem___l_linestatus: lineitem___l_linestatus,
        sum_qty: sum_qty,
        sum_base_price: sum_base_price,
        sum_disc_price: sum_disc_price,
        sum_charge: sum_charge,
        avg_qty: avg_qty,
        avg_price: avg_price,
        avg_disc: avg_disc,
        count_order: count_order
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
    avg_qty = p_tuples[p_i].avg_qty;
    avg_price = p_tuples[p_i].avg_price;
    avg_disc = p_tuples[p_i].avg_disc;
    count_order = p_tuples[p_i].count_order;
    this.results.push({
        lineitem___l_returnflag: lineitem___l_returnflag,
        lineitem___l_linestatus: lineitem___l_linestatus,
        sum_qty: sum_qty,
        sum_base_price: sum_base_price,
        sum_disc_price: sum_disc_price,
        sum_charge: sum_charge,
        avg_qty: avg_qty,
        avg_price: avg_price,
        avg_disc: avg_disc,
        count_order: count_order
    });
}
```