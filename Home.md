Welcome to the TEST wiki!
(package com.example.mohamed.sunshine;

import android.app.Activity;
import android.os.Bundle;
import android.widget.ListView;

import java.util.ArrayList;

public class MainActivity extends Activity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        ArrayList details = getListData();
        final ListView lv1 = (ListView) findViewById(R.id.TempList);
        lv1.setAdapter(new CustomAdapter(this, details));
    }

    private ArrayList getListData() {
        ArrayList<Date> results = new ArrayList<Date>();
        Date newsData = new Date();
        newsData.setDay("28");
        newsData.setMonth("Feb");
        newsData.setYear("2015");
        results.add(newsData);

        Date newsData2 = new Date();
        newsData2.setDay("2");
        newsData2.setMonth("April");
        newsData2.setYear("2020");
        results.add(newsData2);
        return results;
    }
}
)