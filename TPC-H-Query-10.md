# TPC-H Query 10

### SQL
``` SQL
select
        c_custkey,
        c_name,
        sum(l_extendedprice * (1 - l_discount)) as revenue,
        c_acctbal,
        n_name,
        c_address,
        c_phone,
        c_comment
from
        customer,
        orders,
        lineitem,
        nation
where
        c_custkey = o_custkey
        and l_orderkey = o_orderkey
        and o_orderdate >= date '1993-10-01'
        and o_orderdate < date '1994-01-01'
        and l_returnflag = 'R'
        and c_nationkey = n_nationkey
group by
        c_custkey,
        c_name,
        c_acctbal,
        c_phone,
        n_name,
        c_address,
        c_comment
order by
        revenue desc
limit 20
```

### Generated Code by [17d31d1](../commit/f680b4b279c1709051ef7cc1b878dcbc7083f85b)
``` JavaScript
var ppppll_table, ppppll_i, ppppll_col_n_name, nation___n_name, ppppll_col_n_nationkey, nation___n_nationkey, pppplrl_table, pppplrl_i, pppplrl_col_c_custkey, customer___c_custkey, pppplrl_col_c_name, customer___c_name, pppplrl_col_c_acctbal, customer___c_acctbal, pppplrl_col_c_address, customer___c_address, pppplrl_col_c_phone, customer___c_phone, pppplrl_col_c_comment, customer___c_comment, pppplrl_col_c_nationkey, customer___c_nationkey, pppplrrp_table, pppplrrp_i, pppplrrp_col_o_orderdate, orders___o_orderdate, pppplrrp_col_o_orderkey, orders___o_orderkey, pppplrrp_col_o_custkey, orders___o_custkey, pppplr_map, pppplr_leftTuple, ppppl_map, ppppl_leftTuple, pppprp_table, pppprp_i, pppprp_col_l_extendedprice, lineitem___l_extendedprice, pppprp_col_l_discount, lineitem___l_discount, pppprp_col_l_orderkey, lineitem___l_orderkey, pppprp_col_l_returnflag, lineitem___l_returnflag, pppp_map, pppp_leftTuple, revenue_calc, pp_map, pp_key, pp_group, pp_i, pp_values, pp_iter, pp_tuple, pp_tupleKey, pp_tupleValue, revenue, p_tuples, p_i, value, numberResults;
numberResults = 0;
p_tuples = [];
pp_map = lf.structs.map.create();
pppp_map = lf.structs.map.create();
ppppl_map = lf.structs.map.create();
ppppll_table = this.store.getTables().get('nation');
ppppll_col_n_name = ppppll_table.getColumns().get('n_name');
ppppll_col_n_nationkey = ppppll_table.getColumns().get('n_nationkey');
for (ppppll_i = 0; ppppll_i < ppppll_table.size(); ppppll_i++) {
    nation___n_name = ppppll_col_n_name[ppppll_i];
    nation___n_nationkey = ppppll_col_n_nationkey.get(ppppll_i);
    ppppl_map.set('' + nation___n_nationkey, {
        nation___n_name: nation___n_name,
        nation___n_nationkey: nation___n_nationkey
    });
}
pppplr_map = lf.structs.map.create();
pppplrl_table = this.store.getTables().get('customer');
pppplrl_col_c_custkey = pppplrl_table.getColumns().get('c_custkey');
pppplrl_col_c_name = pppplrl_table.getColumns().get('c_name');
pppplrl_col_c_acctbal = pppplrl_table.getColumns().get('c_acctbal');
pppplrl_col_c_address = pppplrl_table.getColumns().get('c_address');
pppplrl_col_c_phone = pppplrl_table.getColumns().get('c_phone');
pppplrl_col_c_comment = pppplrl_table.getColumns().get('c_comment');
pppplrl_col_c_nationkey = pppplrl_table.getColumns().get('c_nationkey');
for (pppplrl_i = 0; pppplrl_i < pppplrl_table.size(); pppplrl_i++) {
    customer___c_custkey = pppplrl_col_c_custkey.get(pppplrl_i);
    customer___c_name = pppplrl_col_c_name[pppplrl_i];
    customer___c_acctbal = pppplrl_col_c_acctbal.get(pppplrl_i);
    customer___c_address = pppplrl_col_c_address[pppplrl_i];
    customer___c_phone = pppplrl_col_c_phone[pppplrl_i];
    customer___c_comment = pppplrl_col_c_comment[pppplrl_i];
    customer___c_nationkey = pppplrl_col_c_nationkey.get(pppplrl_i);
    pppplr_map.set('' + customer___c_custkey, {
        customer___c_custkey: customer___c_custkey,
        customer___c_name: customer___c_name,
        customer___c_acctbal: customer___c_acctbal,
        customer___c_address: customer___c_address,
        customer___c_phone: customer___c_phone,
        customer___c_comment: customer___c_comment,
        customer___c_nationkey: customer___c_nationkey
    });
}
pppplrrp_table = this.store.getTables().get('orders');
pppplrrp_col_o_orderdate = pppplrrp_table.getColumns().get('o_orderdate');
pppplrrp_col_o_orderkey = pppplrrp_table.getColumns().get('o_orderkey');
pppplrrp_col_o_custkey = pppplrrp_table.getColumns().get('o_custkey');
for (pppplrrp_i = 0; pppplrrp_i < pppplrrp_table.size(); pppplrrp_i++) {
    orders___o_orderdate = pppplrrp_col_o_orderdate.get(pppplrrp_i);
    orders___o_orderkey = pppplrrp_col_o_orderkey.get(pppplrrp_i);
    orders___o_custkey = pppplrrp_col_o_custkey.get(pppplrrp_i);
    if (orders___o_orderdate >= 749433600000 && orders___o_orderdate < 757382400000) {
        pppplr_leftTuple = pppplr_map.get('' + orders___o_custkey);
        if (pppplr_leftTuple !== undefined) {
            customer___c_custkey = pppplr_leftTuple.customer___c_custkey;
            customer___c_name = pppplr_leftTuple.customer___c_name;
            customer___c_acctbal = pppplr_leftTuple.customer___c_acctbal;
            customer___c_address = pppplr_leftTuple.customer___c_address;
            customer___c_phone = pppplr_leftTuple.customer___c_phone;
            customer___c_comment = pppplr_leftTuple.customer___c_comment;
            customer___c_nationkey = pppplr_leftTuple.customer___c_nationkey;
            ppppl_leftTuple = ppppl_map.get('' + customer___c_nationkey);
            if (ppppl_leftTuple !== undefined) {
                nation___n_name = ppppl_leftTuple.nation___n_name;
                nation___n_nationkey = ppppl_leftTuple.nation___n_nationkey;
                pppp_map.set('' + orders___o_orderkey, {
                    nation___n_name: nation___n_name,
                    nation___n_nationkey: nation___n_nationkey,
                    customer___c_custkey: customer___c_custkey,
                    customer___c_name: customer___c_name,
                    customer___c_acctbal: customer___c_acctbal,
                    customer___c_address: customer___c_address,
                    customer___c_phone: customer___c_phone,
                    customer___c_comment: customer___c_comment,
                    customer___c_nationkey: customer___c_nationkey,
                    orders___o_orderdate: orders___o_orderdate,
                    orders___o_orderkey: orders___o_orderkey,
                    orders___o_custkey: orders___o_custkey
                });
            }
        }
    }
}
pppprp_table = this.store.getTables().get('lineitem');
pppprp_col_l_extendedprice = pppprp_table.getColumns().get('l_extendedprice');
pppprp_col_l_discount = pppprp_table.getColumns().get('l_discount');
pppprp_col_l_orderkey = pppprp_table.getColumns().get('l_orderkey');
pppprp_col_l_returnflag = pppprp_table.getColumns().get('l_returnflag');
for (pppprp_i = 0; pppprp_i < pppprp_table.size(); pppprp_i++) {
    lineitem___l_extendedprice = pppprp_col_l_extendedprice.get(pppprp_i);
    lineitem___l_discount = pppprp_col_l_discount.get(pppprp_i);
    lineitem___l_orderkey = pppprp_col_l_orderkey.get(pppprp_i);
    lineitem___l_returnflag = pppprp_col_l_returnflag[pppprp_i];
    if (lineitem___l_returnflag === 'R') {
        pppp_leftTuple = pppp_map.get('' + lineitem___l_orderkey);
        if (pppp_leftTuple !== undefined) {
            nation___n_name = pppp_leftTuple.nation___n_name;
            nation___n_nationkey = pppp_leftTuple.nation___n_nationkey;
            customer___c_custkey = pppp_leftTuple.customer___c_custkey;
            customer___c_name = pppp_leftTuple.customer___c_name;
            customer___c_acctbal = pppp_leftTuple.customer___c_acctbal;
            customer___c_address = pppp_leftTuple.customer___c_address;
            customer___c_phone = pppp_leftTuple.customer___c_phone;
            customer___c_comment = pppp_leftTuple.customer___c_comment;
            customer___c_nationkey = pppp_leftTuple.customer___c_nationkey;
            orders___o_orderdate = pppp_leftTuple.orders___o_orderdate;
            orders___o_orderkey = pppp_leftTuple.orders___o_orderkey;
            orders___o_custkey = pppp_leftTuple.orders___o_custkey;
            revenue_calc = lineitem___l_extendedprice * (1 - lineitem___l_discount);
            pp_key = '' + customer___c_custkey + '+++' + customer___c_name + '+++' + customer___c_acctbal + '+++' + customer___c_phone + '+++' + nation___n_name + '+++' + customer___c_address + '+++' + customer___c_comment;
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
    customer___c_custkey = parseFloat(pp_values[0]);
    customer___c_name = pp_values[1];
    customer___c_acctbal = parseFloat(pp_values[2]);
    customer___c_phone = pp_values[3];
    nation___n_name = pp_values[4];
    customer___c_address = pp_values[5];
    customer___c_comment = pp_values[6];
    revenue = pp_tupleValue.revenue;
    p_tuples.push({
        customer___c_custkey: customer___c_custkey,
        customer___c_name: customer___c_name,
        customer___c_acctbal: customer___c_acctbal,
        customer___c_phone: customer___c_phone,
        nation___n_name: nation___n_name,
        customer___c_address: customer___c_address,
        customer___c_comment: customer___c_comment,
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
    return 0;
});
for (p_i = 0; p_i < p_tuples.length; p_i++) {
    customer___c_custkey = p_tuples[p_i].customer___c_custkey;
    customer___c_name = p_tuples[p_i].customer___c_name;
    customer___c_acctbal = p_tuples[p_i].customer___c_acctbal;
    customer___c_phone = p_tuples[p_i].customer___c_phone;
    nation___n_name = p_tuples[p_i].nation___n_name;
    customer___c_address = p_tuples[p_i].customer___c_address;
    customer___c_comment = p_tuples[p_i].customer___c_comment;
    revenue = p_tuples[p_i].revenue;
    this.results.push({
        customer___c_custkey: customer___c_custkey,
        customer___c_name: customer___c_name,
        customer___c_acctbal: customer___c_acctbal,
        customer___c_phone: customer___c_phone,
        nation___n_name: nation___n_name,
        customer___c_address: customer___c_address,
        customer___c_comment: customer___c_comment,
        revenue: revenue
    });
    numberResults++;
    if (numberResults >= 20) {
        return;
    }
}
```