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

### Generated Code by [f680b4b](../commit/f680b4b279c1709051ef7cc1b878dcbc7083f85b)
``` JavaScript
var ppll_table, ppll_i, ppll_col_n_name, nation___n_name, ppll_col_n_nationkey, nation___n_nationkey, pplrl_table, pplrl_i, pplrl_col_c_custkey, customer___c_custkey, pplrl_col_c_name, customer___c_name, pplrl_col_c_acctbal, customer___c_acctbal, pplrl_col_c_address, customer___c_address, pplrl_col_c_phone, customer___c_phone, pplrl_col_c_comment, customer___c_comment, pplrl_col_c_nationkey, customer___c_nationkey, pplrrp_table, pplrrp_i, pplrrp_col_o_orderdate, orders___o_orderdate, pplrrp_col_o_orderkey, orders___o_orderkey, pplrrp_col_o_custkey, orders___o_custkey, pplr_map, pplr_leftTuple, ppl_map, ppl_leftTuple, pprp_table, pprp_i, pprp_col_l_extendedprice, lineitem___l_extendedprice, pprp_col_l_discount, lineitem___l_discount, pprp_col_l_orderkey, lineitem___l_orderkey, pprp_col_l_returnflag, lineitem___l_returnflag, pp_map, pp_leftTuple, p_map, p_key, p_group, p_i, p_values, p_iter, p_tuple, p_tupleKey, p_tupleValue, revenue, value, numberResults;
numberResults = 0;
p_map = lf.structs.map.create();
pp_map = lf.structs.map.create();
ppl_map = lf.structs.map.create();
ppll_table = this.store.getTables().get('nation');
ppll_col_n_name = ppll_table.getColumns().get('n_name');
ppll_col_n_nationkey = ppll_table.getColumns().get('n_nationkey');
for (ppll_i = 0; ppll_i < ppll_table.size(); ppll_i++) {
    nation___n_name = ppll_col_n_name[ppll_i];
    nation___n_nationkey = ppll_col_n_nationkey.get(ppll_i);
    ppl_map.set('' + nation___n_nationkey, {
        nation___n_name: nation___n_name,
        nation___n_nationkey: nation___n_nationkey
    });
}
pplr_map = lf.structs.map.create();
pplrl_table = this.store.getTables().get('customer');
pplrl_col_c_custkey = pplrl_table.getColumns().get('c_custkey');
pplrl_col_c_name = pplrl_table.getColumns().get('c_name');
pplrl_col_c_acctbal = pplrl_table.getColumns().get('c_acctbal');
pplrl_col_c_address = pplrl_table.getColumns().get('c_address');
pplrl_col_c_phone = pplrl_table.getColumns().get('c_phone');
pplrl_col_c_comment = pplrl_table.getColumns().get('c_comment');
pplrl_col_c_nationkey = pplrl_table.getColumns().get('c_nationkey');
for (pplrl_i = 0; pplrl_i < pplrl_table.size(); pplrl_i++) {
    customer___c_custkey = pplrl_col_c_custkey.get(pplrl_i);
    customer___c_name = pplrl_col_c_name[pplrl_i];
    customer___c_acctbal = pplrl_col_c_acctbal.get(pplrl_i);
    customer___c_address = pplrl_col_c_address[pplrl_i];
    customer___c_phone = pplrl_col_c_phone[pplrl_i];
    customer___c_comment = pplrl_col_c_comment[pplrl_i];
    customer___c_nationkey = pplrl_col_c_nationkey.get(pplrl_i);
    pplr_map.set('' + customer___c_custkey, {
        customer___c_custkey: customer___c_custkey,
        customer___c_name: customer___c_name,
        customer___c_acctbal: customer___c_acctbal,
        customer___c_address: customer___c_address,
        customer___c_phone: customer___c_phone,
        customer___c_comment: customer___c_comment,
        customer___c_nationkey: customer___c_nationkey
    });
}
pplrrp_table = this.store.getTables().get('orders');
pplrrp_col_o_orderdate = pplrrp_table.getColumns().get('o_orderdate');
pplrrp_col_o_orderkey = pplrrp_table.getColumns().get('o_orderkey');
pplrrp_col_o_custkey = pplrrp_table.getColumns().get('o_custkey');
for (pplrrp_i = 0; pplrrp_i < pplrrp_table.size(); pplrrp_i++) {
    orders___o_orderdate = pplrrp_col_o_orderdate.get(pplrrp_i);
    orders___o_orderkey = pplrrp_col_o_orderkey.get(pplrrp_i);
    orders___o_custkey = pplrrp_col_o_custkey.get(pplrrp_i);
    if (orders___o_orderdate >= 749433600000 && orders___o_orderdate < 757382400000) {
        pplr_leftTuple = pplr_map.get('' + orders___o_custkey);
        if (pplr_leftTuple !== undefined) {
            customer___c_custkey = pplr_leftTuple.customer___c_custkey;
            customer___c_name = pplr_leftTuple.customer___c_name;
            customer___c_acctbal = pplr_leftTuple.customer___c_acctbal;
            customer___c_address = pplr_leftTuple.customer___c_address;
            customer___c_phone = pplr_leftTuple.customer___c_phone;
            customer___c_comment = pplr_leftTuple.customer___c_comment;
            customer___c_nationkey = pplr_leftTuple.customer___c_nationkey;
            ppl_leftTuple = ppl_map.get('' + customer___c_nationkey);
            if (ppl_leftTuple !== undefined) {
                nation___n_name = ppl_leftTuple.nation___n_name;
                nation___n_nationkey = ppl_leftTuple.nation___n_nationkey;
                pp_map.set('' + orders___o_orderkey, {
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
pprp_table = this.store.getTables().get('lineitem');
pprp_col_l_extendedprice = pprp_table.getColumns().get('l_extendedprice');
pprp_col_l_discount = pprp_table.getColumns().get('l_discount');
pprp_col_l_orderkey = pprp_table.getColumns().get('l_orderkey');
pprp_col_l_returnflag = pprp_table.getColumns().get('l_returnflag');
for (pprp_i = 0; pprp_i < pprp_table.size(); pprp_i++) {
    lineitem___l_extendedprice = pprp_col_l_extendedprice.get(pprp_i);
    lineitem___l_discount = pprp_col_l_discount.get(pprp_i);
    lineitem___l_orderkey = pprp_col_l_orderkey.get(pprp_i);
    lineitem___l_returnflag = pprp_col_l_returnflag[pprp_i];
    if (lineitem___l_returnflag === 'R') {
        pp_leftTuple = pp_map.get('' + lineitem___l_orderkey);
        if (pp_leftTuple !== undefined) {
            nation___n_name = pp_leftTuple.nation___n_name;
            nation___n_nationkey = pp_leftTuple.nation___n_nationkey;
            customer___c_custkey = pp_leftTuple.customer___c_custkey;
            customer___c_name = pp_leftTuple.customer___c_name;
            customer___c_acctbal = pp_leftTuple.customer___c_acctbal;
            customer___c_address = pp_leftTuple.customer___c_address;
            customer___c_phone = pp_leftTuple.customer___c_phone;
            customer___c_comment = pp_leftTuple.customer___c_comment;
            customer___c_nationkey = pp_leftTuple.customer___c_nationkey;
            orders___o_orderdate = pp_leftTuple.orders___o_orderdate;
            orders___o_orderkey = pp_leftTuple.orders___o_orderkey;
            orders___o_custkey = pp_leftTuple.orders___o_custkey;
            p_key = '' + customer___c_custkey + '+++' + customer___c_name + '+++' + customer___c_acctbal + '+++' + customer___c_phone + '+++' + nation___n_name + '+++' + customer___c_address + '+++' + customer___c_comment;
            if (!p_map.get(p_key)) {
                p_map.set(p_key, {});
            }
            p_group = p_map.get(p_key);
            if (p_group.revenue === undefined) {
                p_group.revenue = lineitem___l_extendedprice * (1 - lineitem___l_discount);
            } else {
                p_group.revenue = p_group.revenue + lineitem___l_extendedprice * (1 - lineitem___l_discount);
            }
        }
    }
}
p_iter = p_map.entries();
while ((p_tuple = p_iter.next().value) !== undefined) {
    p_tupleKey = p_tuple[0];
    p_tupleValue = p_tuple[1];
    p_values = p_tupleKey.split('+++');
    customer___c_custkey = parseFloat(p_values[0]);
    customer___c_name = p_values[1];
    customer___c_acctbal = parseFloat(p_values[2]);
    customer___c_phone = p_values[3];
    nation___n_name = p_values[4];
    customer___c_address = p_values[5];
    customer___c_comment = p_values[6];
    revenue = p_tupleValue.revenue;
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