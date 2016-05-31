# TPC-H Query 3

### SQL
``` SQL
select
        l_orderkey,
        sum(l_extendedprice * (1 - l_discount)) as revenue,
        o_orderdate,
        o_shippriority
from
        customer,
        orders,
        lineitem
where
        c_mktsegment = 'BUILDING'
        and c_custkey = o_custkey
        and l_orderkey = o_orderkey
        and o_orderdate < date '1995-03-15'
        and l_shipdate > date '1995-03-15'
group by
        l_orderkey,
        o_orderdate,
        o_shippriority
order by
        revenue desc,
        o_orderdate
limit 10
```

### Generated Code by [17d31d1](../commit/f680b4b279c1709051ef7cc1b878dcbc7083f85b)
``` JavaScript
var ppppllp_table, ppppllp_i, ppppllp_col_c_mktsegment, customer___c_mktsegment, ppppllp_col_c_custkey, customer___c_custkey, pppplrp_table, pppplrp_i, pppplrp_col_o_orderdate, orders___o_orderdate, pppplrp_col_o_custkey, orders___o_custkey, pppplrp_col_o_orderkey, orders___o_orderkey, pppplrp_col_o_shippriority, orders___o_shippriority, ppppl_map, ppppl_leftTuple, pppprp_table, pppprp_i, pppprp_col_l_orderkey, lineitem___l_orderkey, pppprp_col_l_extendedprice, lineitem___l_extendedprice, pppprp_col_l_discount, lineitem___l_discount, pppprp_col_l_shipdate, lineitem___l_shipdate, pppp_map, pppp_leftTuple, revenue_calc, pp_map, pp_key, pp_group, pp_i, pp_values, pp_iter, pp_tuple, pp_tupleKey, pp_tupleValue, revenue, p_tuples, p_i, value, numberResults;
numberResults = 0;
p_tuples = [];
pp_map = lf.structs.map.create();
pppp_map = lf.structs.map.create();
ppppl_map = lf.structs.map.create();
ppppllp_table = this.store.getTables().get('customer');
ppppllp_col_c_mktsegment = ppppllp_table.getColumns().get('c_mktsegment');
ppppllp_col_c_custkey = ppppllp_table.getColumns().get('c_custkey');
for (ppppllp_i = 0; ppppllp_i < ppppllp_table.size(); ppppllp_i++) {
    customer___c_mktsegment = ppppllp_col_c_mktsegment[ppppllp_i];
    customer___c_custkey = ppppllp_col_c_custkey.get(ppppllp_i);
    if (customer___c_mktsegment === 'BUILDING') {
        ppppl_map.set('' + customer___c_custkey, {
            customer___c_mktsegment: customer___c_mktsegment,
            customer___c_custkey: customer___c_custkey
        });
    }
}
pppplrp_table = this.store.getTables().get('orders');
pppplrp_col_o_orderdate = pppplrp_table.getColumns().get('o_orderdate');
pppplrp_col_o_custkey = pppplrp_table.getColumns().get('o_custkey');
pppplrp_col_o_orderkey = pppplrp_table.getColumns().get('o_orderkey');
pppplrp_col_o_shippriority = pppplrp_table.getColumns().get('o_shippriority');
for (pppplrp_i = 0; pppplrp_i < pppplrp_table.size(); pppplrp_i++) {
    orders___o_orderdate = pppplrp_col_o_orderdate.get(pppplrp_i);
    orders___o_custkey = pppplrp_col_o_custkey.get(pppplrp_i);
    orders___o_orderkey = pppplrp_col_o_orderkey.get(pppplrp_i);
    orders___o_shippriority = pppplrp_col_o_shippriority.get(pppplrp_i);
    if (orders___o_orderdate < 795225600000) {
        ppppl_leftTuple = ppppl_map.get('' + orders___o_custkey);
        if (ppppl_leftTuple !== undefined) {
            customer___c_mktsegment = ppppl_leftTuple.customer___c_mktsegment;
            customer___c_custkey = ppppl_leftTuple.customer___c_custkey;
            pppp_map.set('' + orders___o_orderkey, {
                customer___c_mktsegment: customer___c_mktsegment,
                customer___c_custkey: customer___c_custkey,
                orders___o_orderdate: orders___o_orderdate,
                orders___o_custkey: orders___o_custkey,
                orders___o_orderkey: orders___o_orderkey,
                orders___o_shippriority: orders___o_shippriority
            });
        }
    }
}
pppprp_table = this.store.getTables().get('lineitem');
pppprp_col_l_orderkey = pppprp_table.getColumns().get('l_orderkey');
pppprp_col_l_extendedprice = pppprp_table.getColumns().get('l_extendedprice');
pppprp_col_l_discount = pppprp_table.getColumns().get('l_discount');
pppprp_col_l_shipdate = pppprp_table.getColumns().get('l_shipdate');
for (pppprp_i = 0; pppprp_i < pppprp_table.size(); pppprp_i++) {
    lineitem___l_orderkey = pppprp_col_l_orderkey.get(pppprp_i);
    lineitem___l_extendedprice = pppprp_col_l_extendedprice.get(pppprp_i);
    lineitem___l_discount = pppprp_col_l_discount.get(pppprp_i);
    lineitem___l_shipdate = pppprp_col_l_shipdate.get(pppprp_i);
    if (lineitem___l_shipdate > 795225600000) {
        pppp_leftTuple = pppp_map.get('' + lineitem___l_orderkey);
        if (pppp_leftTuple !== undefined) {
            customer___c_mktsegment = pppp_leftTuple.customer___c_mktsegment;
            customer___c_custkey = pppp_leftTuple.customer___c_custkey;
            orders___o_orderdate = pppp_leftTuple.orders___o_orderdate;
            orders___o_custkey = pppp_leftTuple.orders___o_custkey;
            orders___o_orderkey = pppp_leftTuple.orders___o_orderkey;
            orders___o_shippriority = pppp_leftTuple.orders___o_shippriority;
            revenue_calc = lineitem___l_extendedprice * (1 - lineitem___l_discount);
            pp_key = '' + lineitem___l_orderkey + '+++' + orders___o_orderdate + '+++' + orders___o_shippriority;
            if (!pp_map.get(pp_key)) {
                pp_map.set(pp_key, {});
            }
            pp_group = pp_map.get(pp_key);
            if (pp_group.revenue === undefined) {
                pp_group.revenue = revenue_calc;
            } else {
                pp_group.revenue = pp_group.revenue + revenue_calc;
            }
        }
    }
}
pp_iter = pp_map.entries();
while ((pp_tuple = pp_iter.next().value) !== undefined) {
    pp_tupleKey = pp_tuple[0];
    pp_tupleValue = pp_tuple[1];
    pp_values = pp_tupleKey.split('+++');
    lineitem___l_orderkey = parseFloat(pp_values[0]);
    orders___o_orderdate = parseFloat(pp_values[1]);
    orders___o_shippriority = parseFloat(pp_values[2]);
    revenue = pp_tupleValue.revenue;
    p_tuples.push({
        lineitem___l_orderkey: lineitem___l_orderkey,
        orders___o_orderdate: orders___o_orderdate,
        orders___o_shippriority: orders___o_shippriority,
        revenue: revenue
    });
}
p_tuples.sort(function (tuple1, tuple2) {
    if (tuple1.revenue < tuple2.revenue) {
        return 1;
    }
    if (tuple1.revenue > tuple2.revenue) {
        return -1;
    }
    if (tuple1.orders___o_orderdate < tuple2.orders___o_orderdate) {
        return -1;
    }
    if (tuple1.orders___o_orderdate > tuple2.orders___o_orderdate) {
        return 1;
    }
    return 0;
});
for (p_i = 0; p_i < p_tuples.length; p_i++) {
    lineitem___l_orderkey = p_tuples[p_i].lineitem___l_orderkey;
    orders___o_orderdate = p_tuples[p_i].orders___o_orderdate;
    orders___o_shippriority = p_tuples[p_i].orders___o_shippriority;
    revenue = p_tuples[p_i].revenue;
    this.results.push({
        lineitem___l_orderkey: lineitem___l_orderkey,
        orders___o_orderdate: new Date(orders___o_orderdate),
        orders___o_shippriority: orders___o_shippriority,
        revenue: revenue
    });
    numberResults++;
    if (numberResults >= 10) {
        return;
    }
}
```