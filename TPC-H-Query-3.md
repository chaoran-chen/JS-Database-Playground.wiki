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

### Generated Code by [f680b4b](../commit/f680b4b279c1709051ef7cc1b878dcbc7083f85b)
``` JavaScript
var pppllp_table, pppllp_i, pppllp_col_c_mktsegment, customer___c_mktsegment, pppllp_col_c_custkey, customer___c_custkey, ppplrp_table, ppplrp_i, ppplrp_col_o_orderdate, orders___o_orderdate, ppplrp_col_o_custkey, orders___o_custkey, ppplrp_col_o_orderkey, orders___o_orderkey, ppplrp_col_o_shippriority, orders___o_shippriority, pppl_map, pppl_leftTuple, ppprp_table, ppprp_i, ppprp_col_l_orderkey, lineitem___l_orderkey, ppprp_col_l_extendedprice, lineitem___l_extendedprice, ppprp_col_l_discount, lineitem___l_discount, ppprp_col_l_shipdate, lineitem___l_shipdate, ppp_map, ppp_leftTuple, pp_map, pp_key, pp_group, pp_i, pp_values, pp_iter, pp_tuple, pp_tupleKey, pp_tupleValue, revenue, p_tuples, p_i, value, numberResults;
numberResults = 0;
p_tuples = [];
pp_map = lf.structs.map.create();
ppp_map = lf.structs.map.create();
pppl_map = lf.structs.map.create();
pppllp_table = this.store.getTables().get('customer');
pppllp_col_c_mktsegment = pppllp_table.getColumns().get('c_mktsegment');
pppllp_col_c_custkey = pppllp_table.getColumns().get('c_custkey');
for (pppllp_i = 0; pppllp_i < pppllp_table.size(); pppllp_i++) {
    customer___c_mktsegment = pppllp_col_c_mktsegment[pppllp_i];
    customer___c_custkey = pppllp_col_c_custkey.get(pppllp_i);
    if (customer___c_mktsegment === 'BUILDING') {
        pppl_map.set('' + customer___c_custkey, {
            customer___c_mktsegment: customer___c_mktsegment,
            customer___c_custkey: customer___c_custkey
        });
    }
}
ppplrp_table = this.store.getTables().get('orders');
ppplrp_col_o_orderdate = ppplrp_table.getColumns().get('o_orderdate');
ppplrp_col_o_custkey = ppplrp_table.getColumns().get('o_custkey');
ppplrp_col_o_orderkey = ppplrp_table.getColumns().get('o_orderkey');
ppplrp_col_o_shippriority = ppplrp_table.getColumns().get('o_shippriority');
for (ppplrp_i = 0; ppplrp_i < ppplrp_table.size(); ppplrp_i++) {
    orders___o_orderdate = ppplrp_col_o_orderdate.get(ppplrp_i);
    orders___o_custkey = ppplrp_col_o_custkey.get(ppplrp_i);
    orders___o_orderkey = ppplrp_col_o_orderkey.get(ppplrp_i);
    orders___o_shippriority = ppplrp_col_o_shippriority.get(ppplrp_i);
    if (orders___o_orderdate < 795225600000) {
        pppl_leftTuple = pppl_map.get('' + orders___o_custkey);
        if (pppl_leftTuple !== undefined) {
            customer___c_mktsegment = pppl_leftTuple.customer___c_mktsegment;
            customer___c_custkey = pppl_leftTuple.customer___c_custkey;
            ppp_map.set('' + orders___o_orderkey, {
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
ppprp_table = this.store.getTables().get('lineitem');
ppprp_col_l_orderkey = ppprp_table.getColumns().get('l_orderkey');
ppprp_col_l_extendedprice = ppprp_table.getColumns().get('l_extendedprice');
ppprp_col_l_discount = ppprp_table.getColumns().get('l_discount');
ppprp_col_l_shipdate = ppprp_table.getColumns().get('l_shipdate');
for (ppprp_i = 0; ppprp_i < ppprp_table.size(); ppprp_i++) {
    lineitem___l_orderkey = ppprp_col_l_orderkey.get(ppprp_i);
    lineitem___l_extendedprice = ppprp_col_l_extendedprice.get(ppprp_i);
    lineitem___l_discount = ppprp_col_l_discount.get(ppprp_i);
    lineitem___l_shipdate = ppprp_col_l_shipdate.get(ppprp_i);
    if (lineitem___l_shipdate > 795225600000) {
        ppp_leftTuple = ppp_map.get('' + lineitem___l_orderkey);
        if (ppp_leftTuple !== undefined) {
            customer___c_mktsegment = ppp_leftTuple.customer___c_mktsegment;
            customer___c_custkey = ppp_leftTuple.customer___c_custkey;
            orders___o_orderdate = ppp_leftTuple.orders___o_orderdate;
            orders___o_custkey = ppp_leftTuple.orders___o_custkey;
            orders___o_orderkey = ppp_leftTuple.orders___o_orderkey;
            orders___o_shippriority = ppp_leftTuple.orders___o_shippriority;
            pp_key = '' + lineitem___l_orderkey + '+++' + orders___o_orderdate + '+++' + orders___o_shippriority;
            if (!pp_map.get(pp_key)) {
                pp_map.set(pp_key, {});
            }
            pp_group = pp_map.get(pp_key);
            if (pp_group.revenue === undefined) {
                pp_group.revenue = lineitem___l_extendedprice * (1 - lineitem___l_discount);
            } else {
                pp_group.revenue = pp_group.revenue + lineitem___l_extendedprice * (1 - lineitem___l_discount);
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