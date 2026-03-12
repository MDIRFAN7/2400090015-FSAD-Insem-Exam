# 2400090015-FSAD-Insem-Exam
package com.klef.fsad.exam;

import org.hibernate.Session;
import org.hibernate.SessionFactory;
import org.hibernate.Transaction;
import org.hibernate.cfg.Configuration;
import org.hibernate.query.Query;

public class ClientDemo 
{
    public static void main(String[] args) 
    {
        Configuration cfg = new Configuration();
        cfg.configure("hibernate.cfg.xml");
        cfg.addAnnotatedClass(Payment.class);

        SessionFactory sf = cfg.buildSessionFactory();
        Session session = sf.openSession();

        Transaction tx = session.beginTransaction();

        Payment p = new Payment();
        p.setName("Irfan");
        p.setDate("12-03-2026");
        p.setStatus("Completed");
        p.setAmount(1500);

        session.save(p);

        tx.commit();
        System.out.println("Payment Record Inserted Successfully");

        session.beginTransaction();

        String hql = "delete from Payment where id = :pid";

        Query q = session.createQuery(hql);
        q.setParameter("pid", 1);

        int result = q.executeUpdate();

        session.getTransaction().commit();

        System.out.println("Number of Records Deleted: " + result);

        session.close();
        sf.close();
    }
}
